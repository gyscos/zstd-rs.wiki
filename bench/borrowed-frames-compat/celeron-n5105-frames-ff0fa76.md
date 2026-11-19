| benchmark | machine | 395d82a | 5c870c0 | ff0fa76 | noise |
|---|---|---|---|---|---|
| `frames/2_workers_100x256B` | Celeron N5105 | 809 µs | +1.2% | +1.0% | ±1.0% |
| `frames/2_workers_alternating_prefix_100x256B` | Celeron N5105 | 600 µs | -0.1% | +1.0% | ±1.4% |
| `frames/2_workers_prefix_100x256B` | Celeron N5105 | 353 µs | +0.0% | -0.2% | ±1.2% |
| `frames/no_workers_100x256B` | Celeron N5105 | 810 µs | -0.1% | +0.2% | ±0.8% |
| `safe_stream/compress_stream2_64B_chunks` | Celeron N5105 | 978 µs | -1.0% | -1.3% | ±1.2% |
| `safe_stream/decompress_stream_64B_chunks` | Celeron N5105 | 376 µs | -0.6% | +0.3% | ±0.2% |
| `with_context/decode_100x256B` | Celeron N5105 | 329 µs | +0.2% | +0.2% | ±0.5% |
| `with_context/encode_100x256B` | Celeron N5105 | 932 µs | -0.3% | -1.4% | ±0.9% |
