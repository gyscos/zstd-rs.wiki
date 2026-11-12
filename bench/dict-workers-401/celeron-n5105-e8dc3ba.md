| benchmark | machine | main (5c4970b) | dict-workers-401 (e8dc3ba) | noise |
|---|---|---|---|---|
| `bulk/compress/128KiB` | Celeron N5105 | 839 µs | +0.2% | ±1.0% |
| `bulk/compress/4KiB` | Celeron N5105 | 37 µs | +0.0% | ±1.4% |
| `bulk/compress/4MiB` | Celeron N5105 | 27.3 ms | +0.8% | ±1.5% |
| `bulk/compress/64B` | Celeron N5105 | 2.53 µs | -1.6% ** | ±0.6% |
| `bulk/decompress/128KiB` | Celeron N5105 | 342 µs | -0.2% | ±0.1% |
| `bulk/decompress/4KiB` | Celeron N5105 | 16.9 µs | -0.1% | ±0.4% |
| `bulk/decompress/4MiB` | Celeron N5105 | 10.7 ms | -0.2% | ±0.8% |
| `bulk/decompress/64B` | Celeron N5105 | 83.1 ns | +1.2% ** | ±0.6% |
| `bulk/decompress_cursor/128KiB` | Celeron N5105 | 342 µs | +0.0% | ±0.0% |
| `bulk/decompress_cursor/4KiB` | Celeron N5105 | 16.9 µs | +0.2% | ±0.3% |
| `bulk/decompress_cursor/4MiB` | Celeron N5105 | 10.7 ms | -0.3% | ±0.4% |
| `bulk/decompress_cursor/64B` | Celeron N5105 | 92.8 ns | +0.2% | ±1.1% |
| `frames/2_workers_100x256B` | Celeron N5105 | 812 µs | +12.3% | ±16.2% |
| `frames/2_workers_alternating_prefix_100x256B` | Celeron N5105 | 599 µs | +8.9% | ±11.6% |
| `frames/2_workers_prefix_100x256B` | Celeron N5105 | 351 µs | +0.0% | ±1.6% |
| `frames/no_workers_100x256B` | Celeron N5105 | 811 µs | +11.7% | ±16.4% |
| `records/compress_dict/coffee-comments` | Celeron N5105 | 11.7 ms | +0.8% | ±1.7% |
| `records/compress_dict/coffee-posts` | Celeron N5105 | 34.5 ms | +0.4% | ±0.4% |
| `records/compress_dict/coffee-users` | Celeron N5105 | 11.5 ms | +2.2% ** | ±0.7% |
| `records/compress_dict/coffee-votes` | Celeron N5105 | 3.02 ms | +3.5% | ±4.7% |
| `records/compress_plain/coffee-comments` | Celeron N5105 | 20.3 ms | +15.8% | ±18.7% |
| `records/compress_plain/coffee-posts` | Celeron N5105 | 42.8 ms | +15.7% | ±27.1% |
| `records/compress_plain/coffee-users` | Celeron N5105 | 21.9 ms | +14.7% | ±20.8% |
| `records/compress_plain/coffee-votes` | Celeron N5105 | 11.9 ms | +6.7% | ±9.9% |
| `records/compress_prepared_dict/coffee-comments` | Celeron N5105 | 11.7 ms | +0.7% | ±2.4% |
| `records/compress_prepared_dict/coffee-posts` | Celeron N5105 | 34.3 ms | +1.2% | ±1.9% |
| `records/compress_prepared_dict/coffee-users` | Celeron N5105 | 11.5 ms | +1.5% | ±1.5% |
| `records/compress_prepared_dict/coffee-votes` | Celeron N5105 | 3.02 ms | +1.9% | ±1.7% |
| `records/decompress_dict/coffee-comments` | Celeron N5105 | 2.96 ms | -1.7% | ±3.0% |
| `records/decompress_dict/coffee-posts` | Celeron N5105 | 9.81 ms | -0.5% | ±0.3% |
| `records/decompress_dict/coffee-users` | Celeron N5105 | 2.82 ms | -0.2% | ±0.7% |
| `records/decompress_dict/coffee-votes` | Celeron N5105 | 650 µs | -0.6% | ±1.3% |
| `records/decompress_plain/coffee-comments` | Celeron N5105 | 6.8 ms | -0.1% | ±0.5% |
| `records/decompress_plain/coffee-posts` | Celeron N5105 | 13.6 ms | -0.2% | ±0.4% |
| `records/decompress_plain/coffee-users` | Celeron N5105 | 7.47 ms | -0.1% | ±0.4% |
| `records/decompress_plain/coffee-votes` | Celeron N5105 | 2.48 ms | -0.6% | ±0.9% |
| `records/decompress_prepared_dict/coffee-comments` | Celeron N5105 | 2.95 ms | -0.8% | ±2.2% |
| `records/decompress_prepared_dict/coffee-posts` | Celeron N5105 | 9.77 ms | -0.1% | ±0.1% |
| `records/decompress_prepared_dict/coffee-users` | Celeron N5105 | 2.82 ms | -0.4% | ±0.5% |
| `records/decompress_prepared_dict/coffee-votes` | Celeron N5105 | 649 µs | -0.5% | ±1.1% |
| `safe_stream/compress_stream2_64B_chunks` | Celeron N5105 | 975 µs | +1.1% ** | ±0.2% |
| `safe_stream/decompress_stream_64B_chunks` | Celeron N5105 | 371 µs | +0.8% | ±0.3% |
| `stream/decode_all/128KiB` | Celeron N5105 | 373 µs | +1.2% ** | ±0.4% |
| `stream/decode_all/4KiB` | Celeron N5105 | 18.2 µs | +0.0% | ±0.6% |
| `stream/decode_all/4MiB` | Celeron N5105 | 16.1 ms | -23.6% ** | ±0.2% |
| `stream/decode_all/64B` | Celeron N5105 | 860 ns | -3.8% ** | ±0.3% |
| `stream/encode_all/128KiB` | Celeron N5105 | 978 µs | +0.4% | ±1.9% |
| `stream/encode_all/4KiB` | Celeron N5105 | 44.2 µs | +1.6% | ±1.7% |
| `stream/encode_all/4MiB` | Celeron N5105 | 30.2 ms | -0.5% | ±1.8% |
| `stream/encode_all/64B` | Celeron N5105 | 4.26 µs | -2.1% | ±6.4% |
| `stream/read_decoder_256B_reads/128KiB` | Celeron N5105 | 381 µs | -0.9% | ±1.4% |
| `stream/read_decoder_256B_reads/4KiB` | Celeron N5105 | 18.9 µs | -0.2% | ±0.6% |
| `stream/read_decoder_256B_reads/4MiB` | Celeron N5105 | 12 ms | +0.2% | ±0.8% |
| `stream/read_decoder_256B_reads/64B` | Celeron N5105 | 743 ns | +2.1% ** | ±0.4% |
| `stream/write_decoder_512B_writes/128KiB` | Celeron N5105 | 373 µs | -0.7% | ±1.2% |
| `stream/write_decoder_512B_writes/4KiB` | Celeron N5105 | 18.6 µs | -0.7% | ±1.5% |
| `stream/write_decoder_512B_writes/4MiB` | Celeron N5105 | 12.2 ms | -1.1% | ±0.9% |
| `stream/write_decoder_512B_writes/64B` | Celeron N5105 | 799 ns | -3.8% | ±18.7% |
| `stream/write_encoder_512B_writes/128KiB` | Celeron N5105 | 948 µs | +1.1% ** | ±0.2% |
| `stream/write_encoder_512B_writes/4KiB` | Celeron N5105 | 106 µs | +0.8% | ±1.1% |
| `stream/write_encoder_512B_writes/4MiB` | Celeron N5105 | 30.2 ms | +1.3% | ±1.1% |
| `stream/write_encoder_512B_writes/64B` | Celeron N5105 | 68.3 µs | +0.4% | ±1.3% |
| `with_context/decode_100x256B` | Celeron N5105 | 329 µs | +0.5% | ±0.8% |
| `with_context/encode_100x256B` | Celeron N5105 | 921 µs | +5.3% ** | ±1.5% |
