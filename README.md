# LSB Image Steganography

A command-line tool written in C that hides a secret file inside a 24-bit BMP image using the **Least Significant Bit (LSB)** technique, and extracts it back later. The stego image looks identical to the original.

---

## Table of Contents

- [What is Steganography?](#what-is-steganography)
- [How LSB Works](#how-lsb-works)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Build](#build)
- [Usage](#usage)
- [Quick Demo](#quick-demo)
- [Limitations](#limitations)
- [Error Messages](#error-messages)
- [Future Scope](#future-scope)
- [Author](#author)

---

## What is Steganography?

Steganography is the practice of hiding information inside another medium, such as an image. Unlike encryption, which makes a message unreadable, steganography hides the *existence* of the message itself.

## How LSB Works

Each pixel color is stored in a byte (8 bits). Changing only the last bit alters the color by at most 1 out of 255, which the human eye cannot notice.

```
Image byte:   1 0 1 1 0 1 0 0
Secret bit:                 1
Stego byte:   1 0 1 1 0 1 0 1   <- imperceptible change
```

One secret byte needs **8 image bytes** (one bit per image byte).

---

## Project Structure

```
LSB_ImageStagenography/
├── main.c          # Entry point: parses arguments, calls encode/decode
├── encode.c        # Encoding logic (hides data in the BMP)
├── encode.h        # Encoding prototypes and EncodeInfo structure
├── decode.c        # Decoding logic (extracts data from the BMP)
├── decode.h        # Decoding prototypes and DecodeInfo structure
├── common.h        # Shared constants (magic string, buffer sizes)
├── types.h         # Custom types (Status, OperationType enums)
├── beautiful.bmp   # Sample cover image
└── secret.txt      # Sample secret message
```

---

## How It Works

### Encoding

1. Check the secret file size and verify the image has enough capacity.
2. Copy the 54-byte BMP header unchanged.
3. Encode a **magic string** (`#*`) as a signature.
4. Encode the **extension size** and the **extension** (e.g. `.txt`).
5. Encode the **secret file size**.
6. Encode the **secret file data**, one bit per image byte.
7. Copy the remaining image bytes unchanged.

### Decoding

1. Skip the 54-byte BMP header.
2. Decode and verify the magic string.
3. Decode the extension size, extension, and secret file size.
4. Decode the secret data and write it to the output file.

---

## Requirements

- GCC (or any C99-compatible compiler)
- Linux, macOS, or Windows with WSL / MinGW
- A **24-bit BMP** image as the cover image
- A secret file (tested with `.txt`)

---

## Build

Clone the repository:

```bash
git clone https://github.com/Md-shahnawaj0001/stagenography.git
cd stagenography
```

Compile:

```bash
gcc main.c encode.c decode.c -o stego
```

This produces the executable `stego`.

---

## Usage

### Encode (hide a file)

```bash
./stego -e <cover_image.bmp> <secret_file> [output_image.bmp]
```

| Argument | Description |
|---|---|
| `-e` | Select encoding mode |
| `<cover_image.bmp>` | BMP image to hide data in |
| `<secret_file>` | File to hide |
| `[output_image.bmp]` | Optional. Defaults to `steged_img.bmp` |

Example:

```bash
./stego -e beautiful.bmp secret.txt my_stego.bmp
```

### Decode (extract a file)

```bash
./stego -d <stego_image.bmp> [output_file]
```

| Argument | Description |
|---|---|
| `-d` | Select decoding mode |
| `<stego_image.bmp>` | Stego image containing hidden data |
| `[output_file]` | Optional. Defaults to `decoded.txt` |

Example:

```bash
./stego -d my_stego.bmp my_recovered.txt
```

> Note: the cover image comes first, then the secret file. Use the same output file name when you `cat` the result.

---

## Quick Demo

```bash
# 1. Compile
gcc main.c encode.c decode.c -o stego

# 2. Hide secret.txt inside beautiful.bmp
./stego -e beautiful.bmp secret.txt my_stego.bmp

# 3. Extract the hidden message
./stego -d my_stego.bmp my_recovered.txt && cat my_recovered.txt

# 4. Verify the recovered file matches the original
diff secret.txt my_recovered.txt
```

If `diff` prints nothing, the files are identical.

You can also compare the images:

```bash
ls -l beautiful.bmp my_stego.bmp   # same size
```

Open both images; they look identical.

Sample output:

```
INFO: Encoding selected
INFO: Opening required files
...
INFO: ## Encoding completed successfully ##

INFO: Decoding selected
...
INFO: Magic string matched
...
INFO: ## Decoding completed successfully ##
```

To clean up generated files:

```bash
rm -f stego my_stego.bmp my_recovered.txt
```

---

## Limitations

- Only **BMP** is supported (JPEG/PNG use compression that would destroy the hidden bits).
- The BMP must be **24-bit** color.
- The cover image must be large enough:
  `image bytes >= (secret size + overhead) x 8`
- Only `.txt` secret files have been tested.
- The data is hidden, not encrypted.

---

## Error Messages

| Error | Meaning |
|---|---|
| Unsupported operation | Invalid flag (only `-e` or `-d` allowed) |
| Unable to open file | File not found or permission denied |
| Image capacity is insufficient | Cover image is too small for the secret |
| Magic string not found | Image was not encoded by this tool |

---

## Future Scope

- Encrypt or password-protect the data before hiding it
- Support PNG and other lossless formats
- Support more secret file types
- Add a simple GUI

---

## Author

**Md Shahnawaj**
Date: December 2026

- GitHub: [Md-shahnawaj0001](https://github.com/Md-shahnawaj0001)
- LinkedIn: [md-shahnawaj](https://www.linkedin.com/in/md-shahnawaj-9152092b4/)
- Email: mbimdshahnawaj0786@gmail.com

---

## License

This project is open source and available under the [MIT License](LICENSE).
