| benchmark | machine | 395d82a | 5c870c0 | noise |
|---|---|---|---|---|
| `bulk/compress/128KiB` | Celeron N5105 | 845 µs | +0.0% | ±2.3% |
| `bulk/compress/4KiB` | Celeron N5105 | 36.9 µs | -0.3% | ±0.6% |
| `bulk/compress/4MiB` | Celeron N5105 | 27.3 ms | -0.7% | ±0.7% |
| `bulk/compress/64B` | Celeron N5105 | 2.54 µs | -2.2% | ±1.2% |
| `bulk/decompress/128KiB` | Celeron N5105 | 342 µs | +0.1% | ±0.1% |
| `bulk/decompress/4KiB` | Celeron N5105 | 16.9 µs | +0.1% | ±0.3% |
| `bulk/decompress/4MiB` | Celeron N5105 | 10.7 ms | +0.4% | ±0.7% |
| `bulk/decompress/64B` | Celeron N5105 | 85 ns | -0.2% | ±0.6% |
| `bulk/decompress_cursor/128KiB` | Celeron N5105 | 342 µs | +0.1% | ±0.1% |
| `bulk/decompress_cursor/4KiB` | Celeron N5105 | 16.8 µs | -0.2% | ±0.1% |
| `bulk/decompress_cursor/4MiB` | Celeron N5105 | 10.7 ms | +0.7% | ±0.5% |
| `bulk/decompress_cursor/64B` | Celeron N5105 | 94.3 ns | +0.0% | ±0.4% |
| `frames/2_workers_100x256B` | Celeron N5105 | 814 µs | +3.2% ** | ±0.2% |
| `frames/2_workers_alternating_prefix_100x256B` | Celeron N5105 | 601 µs | +3.6% ** | ±0.2% |
| `frames/2_workers_prefix_100x256B` | Celeron N5105 | 352 µs | -0.0% | ±0.7% |
| `frames/no_workers_100x256B` | Celeron N5105 | 814 µs | +2.5% ** | ±0.5% |
| `records/compress_dict/coffee-comments` | Celeron N5105 | 11.7 ms | +0.7% | ±0.4% |
| `records/compress_dict/coffee-posts` | Celeron N5105 | 34.5 ms | +0.0% | ±1.9% |
| `records/compress_dict/coffee-users` | Celeron N5105 | 11.5 ms | -0.2% | ±0.4% |
| `records/compress_dict/coffee-votes` | Celeron N5105 | 3.05 ms | -0.8% | ±1.0% |
| `records/compress_plain/coffee-comments` | Celeron N5105 | 20.5 ms | +0.8% | ±1.5% |
| `records/compress_plain/coffee-posts` | Celeron N5105 | 43.1 ms | +0.3% | ±2.0% |
| `records/compress_plain/coffee-users` | Celeron N5105 | 22.1 ms | +2.1% | ±2.2% |
| `records/compress_plain/coffee-votes` | Celeron N5105 | 11.9 ms | +1.7% | ±1.5% |
| `records/compress_prepared_dict/coffee-comments` | Celeron N5105 | 11.6 ms | -0.1% | ±2.0% |
| `records/compress_prepared_dict/coffee-posts` | Celeron N5105 | 34.6 ms | +0.4% | ±1.3% |
| `records/compress_prepared_dict/coffee-users` | Celeron N5105 | 11.7 ms | -1.3% ** | ±0.3% |
| `records/compress_prepared_dict/coffee-votes` | Celeron N5105 | 3.06 ms | +0.7% | ±0.4% |
| `records/decompress_dict/coffee-comments` | Celeron N5105 | 2.97 ms | -0.7% | ±2.6% |
| `records/decompress_dict/coffee-posts` | Celeron N5105 | 9.84 ms | -0.0% | ±0.9% |
| `records/decompress_dict/coffee-users` | Celeron N5105 | 2.85 ms | -0.8% | ±2.7% |
| `records/decompress_dict/coffee-votes` | Celeron N5105 | 672 µs | -3.1% | ±5.3% |
| `records/decompress_plain/coffee-comments` | Celeron N5105 | 6.82 ms | +0.4% | ±0.1% |
| `records/decompress_plain/coffee-posts` | Celeron N5105 | 13.6 ms | +0.4% | ±0.6% |
| `records/decompress_plain/coffee-users` | Celeron N5105 | 7.49 ms | -0.0% | ±0.9% |
| `records/decompress_plain/coffee-votes` | Celeron N5105 | 2.48 ms | +0.5% | ±0.4% |
| `records/decompress_prepared_dict/coffee-comments` | Celeron N5105 | 2.97 ms | +0.4% | ±2.4% |
| `records/decompress_prepared_dict/coffee-posts` | Celeron N5105 | 9.85 ms | +0.5% | ±0.1% |
| `records/decompress_prepared_dict/coffee-users` | Celeron N5105 | 2.86 ms | -1.3% | ±2.7% |
| `records/decompress_prepared_dict/coffee-votes` | Celeron N5105 | 671 µs | -1.9% | ±5.7% |
| `safe_stream/compress_stream2_64B_chunks` | Celeron N5105 | 990 µs | -2.9% | ±2.4% |
| `safe_stream/decompress_stream_64B_chunks` | Celeron N5105 | 380 µs | -0.8% | ±1.2% |
| `with_context/decode_100x256B` | Celeron N5105 | 329 µs | -0.3% | ±0.7% |
| `with_context/encode_100x256B` | Celeron N5105 | 942 µs | +2.0% | ±1.5% |
