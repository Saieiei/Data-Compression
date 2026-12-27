# Enhancing Data Compression: A Dynamic Programming Approach with Huffman Coding and Burrows-Wheeler Transform

A student project from 2023, written in Python. It tries two known ideas on image files: the Burrows-Wheeler Transform (BWT) and Huffman coding.

## Correction, 27 December 2026

**This page said that both ideas together make an image 22.179 times smaller. That number is wrong. Please do not use it.**

`Huffman + BWT compression.py` reads the file in blocks of 1024 bytes and sorts each block. Then this line keeps only the first 50 bytes of each block:

```python
compressed_bwt_data += bwt_transform[:bwt_chunk_size]
```

The other 974 bytes are thrown away. So the program is not lossless, and nobody can restore the image from its output. Almost the whole number comes from this line, because 1024 / 50 is about 20.5.

You can check it with a file of random bytes. Such a file cannot get much smaller without loss, but this program reports a factor of about 20.

### Results for the test image, a JPEG with 838,648 bits

| Method | Output | Factor |
| --- | ---: | ---: |
| BWT alone | 838,648 bits | 1.000 |
| Huffman coding alone | 834,899 bits | 1.004 |
| BWT and Huffman coding, whole blocks | 834,899 bits | 1.004 |
| BWT and Huffman coding, only 50 bytes of each block (the mistake) | 37,812 bits | not valid |

The code table is not counted here. A real file needs it too.

Two things explain these small numbers:

- A JPEG is already compressed. A lossless method finds almost nothing more to save.
- BWT only changes the order of the bytes. Each byte is as frequent as before, so Huffman coding gives the same size with it or without it. Real tools like bzip2 use a step in between, for example move-to-front coding.

I did not change the program, so everybody can check the mistake.

<details>
<summary>The text of this page before the correction. Its claims about the combined method are wrong.</summary>

#### Overview

This project explores a novel data compression method that combines Huffman coding and Burrows-Wheeler Transform (BWT) to enhance image compression. By leveraging these advanced algorithms, the project demonstrates significant improvements in compression ratios compared to using these techniques individually. Additionally, dynamic programming techniques are applied to optimize the algorithm's efficiency.

#### Features

* Huffman Coding: A lossless data compression technique that assigns shorter codes to frequently occurring symbols, reducing the size of image files without losing quality.
* Burrows-Wheeler Transform (BWT): Reorganizes data to make it more suitable for compression, leading to better compression efficiency when used with Huffman coding.
* Dynamic Programming: Enhances the overall efficiency of the combined compression algorithm, making it suitable for real-world applications.

#### How it works

* Data Gathering: A variety of images with different resolutions and color depths are used to test the compression algorithms.
* Algorithm Implementation: The algorithms are implemented in Python, utilizing the Python Imaging Library (PIL) for image processing.
* Image Compression: Both Huffman and BWT algorithms are applied to the images, and their compression ratios are compared.
* Quality Evaluation: The quality of the compressed images is assessed using Peak Signal to Noise Ratio (PSNR) and Structural Similarity Index (SSIM).
* Result Comparison: The performance of the algorithms is analyzed based on compression ratios, PSNR, and SSIM values.

#### Results (the third one is wrong)

* Huffman Compression: Achieved a compression size of 834,899 bits with a compression factor of 1.004.
* BWT Compression: Achieved a compression size of 838,648 bits with a compression factor of 1.0.
* Combined Huffman + BWT Compression: Achieved a significantly smaller compression size of 37,812 bits with a compression factor of 22.179.

#### Conclusion (wrong, see the correction)

The project demonstrates that combining Huffman coding with BWT, along with dynamic programming, leads to highly efficient image compression. This approach is particularly effective for reducing the storage and transmission requirements of large images, making it a valuable technique for various applications, including medical imaging, remote sensing, and more.

</details>
