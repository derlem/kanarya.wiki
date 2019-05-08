## Models with optimized parameters
| Embedding | Epochs | Hidden size | Learning rate | Mini batch size | rnn layers | f1-score | precision | recall | accuracy
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| GloVe | 150 |32 | 0.15 | 16 | 2 | 0.7685 | 0.7706 | 0.7665 | 0.6241 |
| fastText | 150 | 256 | 0.1 | 16 | 2 | 0.8042 | 0.8351 | 0.7755 | 0.6725 |
| GloVe and fastText | 150 | 256 | 0.1 | 16 | 2 | 0.8334 | 0.8632 | 0.8056 | 0.7144 |
| BERT |  |  |  |  | | | | |

## Models with different learning rates
| Embedding | Epochs | Hidden size | Learning rate | Mini batch size | rnn layers | f1-score | precision | recall | accuracy
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| GloVe | 150 |256 | 0.1 | 16 | 2 | 0.7973 | 0.8379 | 0.7605 | 0.6630 |



