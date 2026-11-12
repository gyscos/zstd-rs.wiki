| benchmark | machine | main (5c4970b) | dict-workers-401 (e8dc3ba) | noise |
|---|---|---|---|---|
| `bulk/compress/128KiB` | Xeon E3-1270 v6 | 345 µs | -2.0% | ±1.3% |
| `bulk/compress/4KiB` | Xeon E3-1270 v6 | 15.7 µs | -1.4% | ±0.7% |
| `bulk/compress/4MiB` | Xeon E3-1270 v6 | 10.8 ms | -0.5% | ±0.5% |
| `bulk/compress/64B` | Xeon E3-1270 v6 | 1.14 µs | +0.2% | ±1.2% |
| `bulk/decompress/128KiB` | Xeon E3-1270 v6 | 130 µs | +0.0% | ±0.4% |
| `bulk/decompress/4KiB` | Xeon E3-1270 v6 | 6.65 µs | -0.2% | ±0.4% |
| `bulk/decompress/4MiB` | Xeon E3-1270 v6 | 4.02 ms | +0.4% | ±0.4% |
| `bulk/decompress/64B` | Xeon E3-1270 v6 | 37.7 ns | +1.4% ** | ±0.4% |
| `bulk/decompress_cursor/128KiB` | Xeon E3-1270 v6 | 130 µs | +0.2% | ±0.1% |
| `bulk/decompress_cursor/4KiB` | Xeon E3-1270 v6 | 6.64 µs | +0.2% | ±0.3% |
| `bulk/decompress_cursor/4MiB` | Xeon E3-1270 v6 | 4.02 ms | +0.3% | ±0.2% |
| `bulk/decompress_cursor/64B` | Xeon E3-1270 v6 | 40.9 ns | -1.1% ** | ±0.1% |
| `frames/2_workers_100x256B` | Xeon E3-1270 v6 | 354 µs | +0.4% | ±0.7% |
| `frames/2_workers_alternating_prefix_100x256B` | Xeon E3-1270 v6 | 272 µs | +0.6% | ±0.3% |
| `frames/2_workers_prefix_100x256B` | Xeon E3-1270 v6 | 184 µs | +0.0% | ±0.1% |
| `frames/no_workers_100x256B` | Xeon E3-1270 v6 | 353 µs | +0.3% | ±0.7% |
| `levels/compress/-5` | Xeon E3-1270 v6 | 11.8 ms | -0.2% | ±0.7% |
| `levels/compress/1` | Xeon E3-1270 v6 | 16 ms | -0.1% | ±1.3% |
| `levels/compress/19` | Xeon E3-1270 v6 | 1.89 s | +0.2% | ±0.9% |
| `levels/compress/3` | Xeon E3-1270 v6 | 26.9 ms | +0.9% | ±1.2% |
| `levels/compress/9` | Xeon E3-1270 v6 | 115 ms | +0.8% | ±5.0% |
| `levels/decompress/-5` | Xeon E3-1270 v6 | 3.77 ms | -0.2% | ±0.1% |
| `levels/decompress/1` | Xeon E3-1270 v6 | 4.72 ms | +0.0% | ±0.2% |
| `levels/decompress/19` | Xeon E3-1270 v6 | 4.94 ms | +0.2% | ±1.0% |
| `levels/decompress/3` | Xeon E3-1270 v6 | 5.84 ms | +0.2% | ±0.2% |
| `levels/decompress/9` | Xeon E3-1270 v6 | 5.08 ms | +0.2% | ±0.7% |
| `records/compress_dict/coffee-comments` | Xeon E3-1270 v6 | 4.93 ms | +0.6% | ±1.1% |
| `records/compress_dict/coffee-posts` | Xeon E3-1270 v6 | 14.9 ms | -0.9% | ±2.3% |
| `records/compress_dict/coffee-users` | Xeon E3-1270 v6 | 4.86 ms | -0.4% | ±1.9% |
| `records/compress_dict/coffee-votes` | Xeon E3-1270 v6 | 1.17 ms | -1.0% | ±1.3% |
| `records/compress_plain/coffee-comments` | Xeon E3-1270 v6 | 8.91 ms | +0.2% | ±0.5% |
| `records/compress_plain/coffee-posts` | Xeon E3-1270 v6 | 18.6 ms | -0.3% | ±0.3% |
| `records/compress_plain/coffee-users` | Xeon E3-1270 v6 | 9.65 ms | +0.1% | ±0.5% |
| `records/compress_plain/coffee-votes` | Xeon E3-1270 v6 | 5.05 ms | -0.4% | ±0.2% |
| `records/compress_prepared_dict/coffee-comments` | Xeon E3-1270 v6 | 4.94 ms | +0.8% | ±0.7% |
| `records/compress_prepared_dict/coffee-posts` | Xeon E3-1270 v6 | 14.9 ms | +1.1% | ±1.4% |
| `records/compress_prepared_dict/coffee-users` | Xeon E3-1270 v6 | 4.89 ms | -1.2% | ±1.1% |
| `records/compress_prepared_dict/coffee-votes` | Xeon E3-1270 v6 | 1.19 ms | +0.2% | ±2.8% |
| `records/decompress_dict/coffee-comments` | Xeon E3-1270 v6 | 1.3 ms | +0.1% | ±0.1% |
| `records/decompress_dict/coffee-posts` | Xeon E3-1270 v6 | 4.07 ms | -0.0% | ±0.8% |
| `records/decompress_dict/coffee-users` | Xeon E3-1270 v6 | 1.31 ms | -0.2% | ±0.5% |
| `records/decompress_dict/coffee-votes` | Xeon E3-1270 v6 | 317 µs | -0.4% | ±0.2% |
| `records/decompress_plain/coffee-comments` | Xeon E3-1270 v6 | 3.04 ms | +0.2% | ±0.5% |
| `records/decompress_plain/coffee-posts` | Xeon E3-1270 v6 | 5.59 ms | +0.3% | ±0.1% |
| `records/decompress_plain/coffee-users` | Xeon E3-1270 v6 | 3.36 ms | -0.4% | ±0.1% |
| `records/decompress_plain/coffee-votes` | Xeon E3-1270 v6 | 1.13 ms | -0.6% | ±0.4% |
| `records/decompress_prepared_dict/coffee-comments` | Xeon E3-1270 v6 | 1.3 ms | +0.3% | ±0.2% |
| `records/decompress_prepared_dict/coffee-posts` | Xeon E3-1270 v6 | 4.07 ms | +0.4% | ±0.4% |
| `records/decompress_prepared_dict/coffee-users` | Xeon E3-1270 v6 | 1.31 ms | -0.3% | ±1.1% |
| `records/decompress_prepared_dict/coffee-votes` | Xeon E3-1270 v6 | 318 µs | -1.0% | ±0.8% |
| `safe_stream/compress_stream2_64B_chunks` | Xeon E3-1270 v6 | 394 µs | +1.3% | ±2.1% |
| `safe_stream/decompress_stream_64B_chunks` | Xeon E3-1270 v6 | 140 µs | +0.2% | ±0.3% |
| `seekable/64_random_256B_reads` | Xeon E3-1270 v6 | 4.49 ms | +0.1% | ±0.3% |
| `seekable/sequential_256B_reads_64KiB` | Xeon E3-1270 v6 | 77.1 µs | +0.7% | ±0.5% |
| `stream/decode_all/128KiB` | Xeon E3-1270 v6 | 139 µs | +0.0% | ±0.4% |
| `stream/decode_all/4KiB` | Xeon E3-1270 v6 | 7.07 µs | +0.1% | ±0.5% |
| `stream/decode_all/4MiB` | Xeon E3-1270 v6 | 4.45 ms | -1.1% | ±1.0% |
| `stream/decode_all/64B` | Xeon E3-1270 v6 | 411 ns | -2.9% ** | ±0.9% |
| `stream/encode_all/128KiB` | Xeon E3-1270 v6 | 384 µs | -1.6% ** | ±0.8% |
| `stream/encode_all/4KiB` | Xeon E3-1270 v6 | 17.7 µs | -1.4% ** | ±0.5% |
| `stream/encode_all/4MiB` | Xeon E3-1270 v6 | 11.4 ms | +2.8% | ±7.8% |
| `stream/encode_all/64B` | Xeon E3-1270 v6 | 1.74 µs | -2.1% | ±6.5% |
| `stream/read_decoder_256B_reads/128KiB` | Xeon E3-1270 v6 | 144 µs | -0.1% | ±0.1% |
| `stream/read_decoder_256B_reads/4KiB` | Xeon E3-1270 v6 | 7.39 µs | -0.1% | ±0.2% |
| `stream/read_decoder_256B_reads/4MiB` | Xeon E3-1270 v6 | 4.48 ms | +0.1% | ±0.5% |
| `stream/read_decoder_256B_reads/64B` | Xeon E3-1270 v6 | 354 ns | +2.7% ** | ±0.4% |
| `stream/write_decoder_512B_writes/128KiB` | Xeon E3-1270 v6 | 138 µs | -0.1% | ±0.6% |
| `stream/write_decoder_512B_writes/4KiB` | Xeon E3-1270 v6 | 7.2 µs | +0.7% | ±0.5% |
| `stream/write_decoder_512B_writes/4MiB` | Xeon E3-1270 v6 | 4.36 ms | +0.0% | ±0.3% |
| `stream/write_decoder_512B_writes/64B` | Xeon E3-1270 v6 | 336 ns | +6.1% ** | ±0.5% |
| `stream/write_encoder_512B_writes/128KiB` | Xeon E3-1270 v6 | 367 µs | +3.2% | ±6.3% |
| `stream/write_encoder_512B_writes/4KiB` | Xeon E3-1270 v6 | 29.3 µs | -1.0% | ±1.5% |
| `stream/write_encoder_512B_writes/4MiB` | Xeon E3-1270 v6 | 11.5 ms | +2.5% | ±7.5% |
| `stream/write_encoder_512B_writes/64B` | Xeon E3-1270 v6 | 14.7 µs | -0.2% | ±1.5% |
| `with_context/decode_100x256B` | Xeon E3-1270 v6 | 154 µs | +0.0% | ±0.4% |
| `with_context/encode_100x256B` | Xeon E3-1270 v6 | 372 µs | -0.9% | ±1.2% |
| `zstdmt/bulk_4_workers_16MiB` | Xeon E3-1270 v6 | 25.3 ms | +0.5% | ±4.5% |
| `zstdmt/write_encoder_4_workers_16MiB` | Xeon E3-1270 v6 | 26.5 ms | -0.9% | ±1.6% |
