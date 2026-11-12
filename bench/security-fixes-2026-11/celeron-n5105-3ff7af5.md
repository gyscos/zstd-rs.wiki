| benchmark | machine | df80a67 | 3ff7af5 | noise |
|---|---|---|---|---|
| `bulk/compress/128KiB` | Celeron N5105 | 880 µs | -1.7% | ±3.4% |
| `bulk/compress/4KiB` | Celeron N5105 | 36.9 µs | -1.0% | ±1.7% |
| `bulk/compress/4MiB` | Celeron N5105 | 27.1 ms | +0.6% | ±0.8% |
| `bulk/compress/64B` | Celeron N5105 | 2.52 µs | +0.3% | ±0.7% |
| `bulk/decompress/128KiB` | Celeron N5105 | 343 µs | -0.1% | ±0.1% |
| `bulk/decompress/4KiB` | Celeron N5105 | 16.9 µs | +0.4% | ±0.3% |
| `bulk/decompress/4MiB` | Celeron N5105 | 10.7 ms | +0.1% | ±0.3% |
| `bulk/decompress/64B` | Celeron N5105 | 88.2 ns | -7.1% ** | ±0.2% |
| `bulk/decompress_cursor/128KiB` | Celeron N5105 | 343 µs | +0.4% | ±1.2% |
| `bulk/decompress_cursor/4KiB` | Celeron N5105 | 16.9 µs | +0.3% | ±1.0% |
| `bulk/decompress_cursor/4MiB` | Celeron N5105 | 10.7 ms | +0.5% | ±1.1% |
| `bulk/decompress_cursor/64B` | Celeron N5105 | 93.3 ns | -1.6% ** | ±0.3% |
| `levels/compress/-5` | Celeron N5105 | 28.3 ms | +0.9% | ±0.8% |
| `levels/compress/1` | Celeron N5105 | 39.5 ms | +0.1% | ±0.2% |
| `levels/compress/19` | Celeron N5105 | 4.89 s | +0.7% | ±2.5% |
| `levels/compress/3` | Celeron N5105 | 60.5 ms | +1.6% | ±1.9% |
| `levels/compress/9` | Celeron N5105 | 344 ms | +3.4% | ±6.6% |
| `levels/decompress/-5` | Celeron N5105 | 9.5 ms | -0.2% | ±0.4% |
| `levels/decompress/1` | Celeron N5105 | 12.8 ms | +0.1% | ±0.6% |
| `levels/decompress/19` | Celeron N5105 | 15.6 ms | +0.0% | ±0.7% |
| `levels/decompress/3` | Celeron N5105 | 16.3 ms | +0.2% | ±1.2% |
| `levels/decompress/9` | Celeron N5105 | 15.3 ms | -0.8% | ±1.1% |
| `records/compress_dict/coffee-comments` | Celeron N5105 | 11.5 ms | +0.4% | ±2.3% |
| `records/compress_dict/coffee-posts` | Celeron N5105 | 34.4 ms | -0.5% | ±0.9% |
| `records/compress_dict/coffee-users` | Celeron N5105 | 11.5 ms | -0.1% | ±0.1% |
| `records/compress_dict/coffee-votes` | Celeron N5105 | 3.06 ms | -1.7% | ±2.5% |
| `records/compress_plain/coffee-comments` | Celeron N5105 | 20.1 ms | +0.8% | ±0.9% |
| `records/compress_plain/coffee-posts` | Celeron N5105 | 42.8 ms | +0.1% | ±0.6% |
| `records/compress_plain/coffee-users` | Celeron N5105 | 22.3 ms | -1.9% | ±1.0% |
| `records/compress_plain/coffee-votes` | Celeron N5105 | 12 ms | -1.8% | ±0.9% |
| `records/compress_prepared_dict/coffee-comments` | Celeron N5105 | 11.6 ms | +0.3% | ±0.6% |
| `records/compress_prepared_dict/coffee-posts` | Celeron N5105 | 34.6 ms | -0.7% | ±0.6% |
| `records/compress_prepared_dict/coffee-users` | Celeron N5105 | 11.5 ms | -0.3% | ±3.0% |
| `records/compress_prepared_dict/coffee-votes` | Celeron N5105 | 3.06 ms | -1.2% ** | ±0.5% |
| `records/decompress_dict/coffee-comments` | Celeron N5105 | 2.91 ms | -0.2% | ±0.8% |
| `records/decompress_dict/coffee-posts` | Celeron N5105 | 9.8 ms | +0.1% | ±1.1% |
| `records/decompress_dict/coffee-users` | Celeron N5105 | 2.83 ms | -0.4% | ±0.8% |
| `records/decompress_dict/coffee-votes` | Celeron N5105 | 658 µs | -0.3% | ±2.0% |
| `records/decompress_plain/coffee-comments` | Celeron N5105 | 6.8 ms | -0.0% | ±0.1% |
| `records/decompress_plain/coffee-posts` | Celeron N5105 | 13.7 ms | -0.1% | ±0.2% |
| `records/decompress_plain/coffee-users` | Celeron N5105 | 7.47 ms | +0.2% | ±0.1% |
| `records/decompress_plain/coffee-votes` | Celeron N5105 | 2.49 ms | +0.5% | ±0.8% |
| `records/decompress_prepared_dict/coffee-comments` | Celeron N5105 | 2.92 ms | -0.5% | ±1.2% |
| `records/decompress_prepared_dict/coffee-posts` | Celeron N5105 | 9.83 ms | -0.2% | ±0.6% |
| `records/decompress_prepared_dict/coffee-users` | Celeron N5105 | 2.81 ms | +0.3% | ±0.3% |
| `records/decompress_prepared_dict/coffee-votes` | Celeron N5105 | 648 µs | +1.2% | ±2.2% |
| `safe_stream/compress_stream2_64B_chunks` | Celeron N5105 | 974 µs | -1.2% | ±4.9% |
| `safe_stream/decompress_stream_64B_chunks` | Celeron N5105 | 374 µs | -0.3% | ±1.6% |
| `seekable/64_random_256B_reads` | Celeron N5105 | 11.8 ms | +0.1% | ±0.2% |
| `seekable/sequential_256B_reads_64KiB` | Celeron N5105 | 200 µs | -0.2% | ±0.3% |
| `stream/decode_all/128KiB` | Celeron N5105 | 375 µs | -0.1% | ±0.5% |
| `stream/decode_all/4KiB` | Celeron N5105 | 18.2 µs | -0.4% | ±0.9% |
| `stream/decode_all/4MiB` | Celeron N5105 | 16.1 ms | +0.7% | ±0.2% |
| `stream/decode_all/64B` | Celeron N5105 | 799 ns | +4.8% ** | ±2.0% |
| `stream/encode_all/128KiB` | Celeron N5105 | 1.02 ms | -2.8% | ±2.3% |
| `stream/encode_all/4KiB` | Celeron N5105 | 44.7 µs | -2.1% ** | ±0.6% |
| `stream/encode_all/4MiB` | Celeron N5105 | 29.8 ms | +0.1% | ±0.5% |
| `stream/encode_all/64B` | Celeron N5105 | 4.06 µs | +2.9% ** | ±1.1% |
| `stream/read_decoder_256B_reads/128KiB` | Celeron N5105 | 380 µs | -0.2% | ±0.2% |
| `stream/read_decoder_256B_reads/4KiB` | Celeron N5105 | 18.9 µs | -0.8% | ±1.1% |
| `stream/read_decoder_256B_reads/4MiB` | Celeron N5105 | 12 ms | -0.2% | ±0.2% |
| `stream/read_decoder_256B_reads/64B` | Celeron N5105 | 711 ns | +0.0% | ±1.8% |
| `stream/write_decoder_512B_writes/128KiB` | Celeron N5105 | 371 µs | -0.1% | ±0.4% |
| `stream/write_decoder_512B_writes/4KiB` | Celeron N5105 | 18.5 µs | -0.1% | ±0.2% |
| `stream/write_decoder_512B_writes/4MiB` | Celeron N5105 | 12.2 ms | +0.1% | ±0.7% |
| `stream/write_decoder_512B_writes/64B` | Celeron N5105 | 667 ns | +1.4% | ±1.7% |
| `stream/write_encoder_512B_writes/128KiB` | Celeron N5105 | 996 µs | -3.6% | ±2.3% |
| `stream/write_encoder_512B_writes/4KiB` | Celeron N5105 | 107 µs | -0.5% | ±1.4% |
| `stream/write_encoder_512B_writes/4MiB` | Celeron N5105 | 29.9 ms | -0.5% | ±0.5% |
| `stream/write_encoder_512B_writes/64B` | Celeron N5105 | 68.8 µs | -0.5% | ±2.1% |
| `with_context/decode_100x256B` | Celeron N5105 | 329 µs | -0.2% | ±0.2% |
| `with_context/encode_100x256B` | Celeron N5105 | 951 µs | -2.2% | ±2.6% |
| `zstdmt/bulk_4_workers_16MiB` | Celeron N5105 | 63.7 ms | +0.2% | ±0.3% |
| `zstdmt/write_encoder_4_workers_16MiB` | Celeron N5105 | 72.8 ms | -2.1% ** | ±0.6% |
