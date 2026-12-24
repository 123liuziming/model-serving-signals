# Inference request traces

Build a Collector with the [model serving trace processor](../../processor/modelservingtraceprocessor/)
and send it the native OTLP traces of a vLLM or SGLang server. The processor
is a separate Go module and can also be added to an existing Collector distribution.

The sample configuration produces the same phase names on both engines.
Filter on `gen_ai.inference.phase` to see this view. A one-token response
omits `inference.decode`.

```text
inference_request
├── inference.scheduler_queue   gen_ai.inference.phase = queue
├── inference.prefill           gen_ai.inference.phase = prefill
└── inference.decode            gen_ai.inference.phase = decode
```

**Timing accuracy.** vLLM reports durations, so this example explicitly enables
`estimate_phase_timestamps`. Its children carry `model_serving_signals.phase.source=estimated`.
SGLang children carry `derived` and use the engine's stage timestamps.

## Build and run

From this directory, with the Go version in the [processor module](../../processor/modelservingtraceprocessor/go.mod)
or newer, run the following commands.

```sh
go run go.opentelemetry.io/collector/cmd/builder@v0.167.0 --config builder.yaml
./bin/mss-collector validate --config collector.yaml
./bin/mss-collector --config collector.yaml
```

[collector.yaml](collector.yaml) listens for OTLP/gRPC on `127.0.0.1:4317` and
writes OTLP JSON lines to `/tmp/mss-traces.jsonl`. Use `MSS_LISTEN` and `MSS_OUTPUT`
to change those defaults. Use a private endpoint and synthetic requests. The file
contains all native attributes and is truncated on startup.

For a Kubernetes sidecar, keep the loopback receiver and mount your Collector
configuration in the model server Pod. The [build](builder.yaml) includes the
`otlp_grpc` exporter. To forward traces, set `service.pipelines.traces.exporters`
to `[otlp_grpc/upstream]`, configure TLS and authentication for your destination
and replace the file exporter with your upstream configuration.

```yaml
exporters:
  otlp_grpc/upstream:
    endpoint: ${env:OTLP_UPSTREAM}
```

### Run the Collector in a Linux container

For a local Docker host, you can build the same Collector for Linux and bind
the OTLP port to localhost. Run these commands from `examples/tracing`.

```sh
go run go.opentelemetry.io/collector/cmd/builder@v0.167.0 --config builder.yaml --skip-compilation
arch=$(docker version --format '{{.Server.Arch}}')
(cd bin && CGO_ENABLED=0 GOOS=linux GOARCH="$arch" go build -trimpath -ldflags="-s -w" -o mss-linux .)
mkdir -p bin/traces
docker run --rm -p 127.0.0.1:4317:4317 \
  -e MSS_LISTEN=0.0.0.0:4317 -e MSS_OUTPUT=/out/mss-traces.jsonl \
  -v "$PWD/bin/mss-linux:/collector:ro" -v "$PWD/collector.yaml:/collector.yaml:ro" \
  -v "$PWD/bin/traces:/out" alpine:3.22 /collector --config=/collector.yaml
```

Pass `--file bin/traces/mss-traces.jsonl` to the verification script below.

## Start a server

Use one server at a time with the OpenTelemetry SDK and OTLP exporter installed.
These commands assume all callers use the alias `trace-demo`, as configured in
`collector.yaml`. Set `MODEL` to a local model directory or a model ID.

```sh
export MODEL=Qwen/Qwen2.5-0.5B-Instruct
```

### vLLM 0.34.0

```sh
OTEL_SERVICE_NAME=vllm OTEL_BSP_SCHEDULE_DELAY=200 \
  vllm serve "$MODEL" --served-model-name trace-demo --port 8000 \
    --otlp-traces-endpoint http://127.0.0.1:4317
```

The processor preserves the measured queue, prefill and decode durations. It
[estimates their position within the request](../../processor/modelservingtraceprocessor/#vllm).
For strict draft semantics, disable `estimate_phase_timestamps` and run
`python3 verify.py vllm --strict`. This keeps the durations on the request
without generating children. A vLLM-only pipeline can omit `groupbytrace`.

### SGLang 0.5.23

```sh
SGLANG_TRACE_LEVEL=3 SGLANG_OTLP_EXPORTER_SCHEDULE_DELAY_MILLIS=200 \
  python3 -m sglang.launch_server --model-path "$MODEL" --served-model-name trace-demo \
    --port 8000 --enable-trace --otlp-service-name sglang \
    --otlp-traces-endpoint 127.0.0.1:4317 --enable-metrics
```

Expect an `inference_request` span with queue and prefill children. Multi-token
responses also have a decode child. The original scheduler spans remain intact.

Route all spans of one trace to the same Collector. `groupbytrace` waits
`MSS_TRACE_WAIT` (default `45s`) after the first batch. Allow for the request,
cold starts and both SDK export delays. A short wait can split the trace. A
longer wait increases memory use and export latency. Size `num_traces` accordingly.

## Verify

From a second terminal in this directory, run the command for the active server.
[verify.py](verify.py) uses the Python standard library and needs access to the output file.

```sh
python3 verify.py vllm --check-metrics
python3 verify.py sglang --check-metrics
```

Each run sends streaming and non-streaming completions for one, two and eight
tokens with distinct W3C trace parents. It checks token totals, request identity
and engine-specific timing. The optional `--check-metrics` compares the count and
sum of native histograms for all three vLLM durations and the SGLang queue.
Use it only on an idle server. Use `--url` and `--file` to change the endpoint
and output path. Keep `--timeout` (default 90 seconds) above the aggregation wait.
