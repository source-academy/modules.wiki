![Source PixNFlix Module](https://i.imgur.com/c9vIsEr.gif)

API documentation for `pix_n_flix` can be found [here](https://source-academy.github.io/modules/documentation).

# Introduction

The `pix_n_flix` library allows Source programmers to process still images and video from a connected camera. 

## Definitions

| Object   | Description                                                                  |
| -------- | ---------------------------------------------------------------------------- |
| `Pixel`  | `Uint8Array`<br>A array of length 4 that contains rgba values from 0 to 255. |
| `Image`  | `Uint8Array[][]`<br>Two-dimensional array of `Pixel`.                        |
| `Filter` | `(source: Uint8Array[][], destination: Uint8Array[][]) => void`<br>A function that takes in the source `Image` and destination `Image` and returns nothing. |

# Implementation
