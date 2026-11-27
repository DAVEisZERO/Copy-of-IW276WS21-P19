# IW276WS21P19 - OCR + Extraktion von Attributbasierte Personenbeschreibung

A tool to extract specific attributes from images containing person descriptions. Intended to run on the Jetson Nano.

![screenshot](./img/screenshot.png)

> This work was done by David Hidalgo León, Jannik Höfler, Matthias Herzog during the IW276 Autonome Systeme Labor at the Karlsruhe University of Applied Sciences (Hochschule Karlruhe - Technik und Wirtschaft) in WS 2021 / 2022.

## Usage

### Requirements

- Jetson Nano
- Jetpack 4.5
- Docker
- Input files in JPEG or PNG format

### Usage Examples

```sh
# run complex extraction on a directory containing multiple english documents, print human readable results on stderr and save a json file with the results
docker run --rm --runtime nvidia -v /path/to/dataset:/data ghcr.io/iw276/iw276ws21-p19:master --skip-download-models --json /data/results.json /data

# run simple extraction
docker run --rm --runtime nvidia -v /path/to/dataset:/data ghcr.io/iw276/iw276ws21-p19:master --skip-download-models --extraction-method simple /data

# run on a single input file
docker run --rm --runtime nvidia -v /path/to/dataset:/data ghcr.io/iw276/iw276ws21-p19:master --skip-download-models /data/file.jpg
```

### CLI Reference

```
usage: oae [-h] [--language {en,de}] [--skip-download-models]
           [--extraction-method {complex,simple}] [--json PATH]
           PATH [PATH ...]

positional arguments:
  PATH

optional arguments:
  -h, --help            show this help message and exit
  --language {en,de}    the language of the input data. default: en
  --skip-download-models
                        don't download models on start
  --extraction-method {complex,simple}
                        choose the extraction method. default: complex
  --json PATH           output the extracted attributes at the specified path
```

## Project Overview

**Copy-of-IW276WS21-P19** is an OCR and natural-language information-extraction pipeline for identifying a described person's visual attributes from a JPEG or PNG document. The application converts each image to text, cleans OCR noise, and then extracts structured attributes such as:

- gender,
- upper-body and lower-body clothing length,
- clothing color for the upper and lower body,
- whether an upper or lower body color is mixed or unrecognized, and
- backpack or bag accessories.

The tool was developed for the **IW276 Autonome Systeme Labor** at Karlsruhe University of Applied Sciences and is designed as a command-line application that can run on a **NVIDIA Jetson Nano**. It is useful for processing batches of person-description documents as well as individual images, and can produce both human-readable terminal output and structured JSON.

## Why This Project Is Useful

The repository demonstrates an end-to-end **computer-vision and NLP data-processing workflow**: an image is read, OCR text is produced, language-specific text preparation is applied, attributes are extracted, and the results are exported for further use. It is not only a model demo; it also includes command-line packaging, batch file traversal, Docker deployment, model preloading, and a reproducible development environment.

## Processing Pipeline

The application uses a staged pipeline in which each stage receives documents and produces documents for the next stage:

```text
JPEG/PNG input
      │
      ▼
Directory/file discovery
      │
      ▼
Tesseract OCR
      │
      ▼
Text and punctuation cleanup
      │
      ▼
Attribute extraction
      ├── Simple: keyword/word-sequence matching
      └── Complex: Stanza POS, lemma, and dependency analysis
      │
      ▼
Human-readable print output and/or JSON export
```

1. **Input discovery** recursively scans directories and accepts `.jpg`, `.jpeg`, and `.png` files.
2. **OCR** uses Tesseract through `tesserocr` to recognize text in each image.
3. **Text preparation** replaces line breaks and OCR artifacts, removes unsupported characters, and normalizes spacing around punctuation.
4. **Attribute extraction** is available in two modes:
   - **Simple extraction** performs language-specific keyword and ordered word-sequence matching.
   - **Complex extraction** uses Stanza linguistic analysis, including tokenization, multi-word expansion, part-of-speech tagging, lemmatization, and dependency parsing.
5. **Output** prints the recognized text and all attribute states to stderr and optionally writes the result to a JSON file.

A document attribute is represented as `1` (detected), `0` (negatively indicated), or `-1` (undefined/not found), making the JSON format suitable as input for a downstream classifier or reporting system.

## Technologies and Tools

| Area | Technology or practice demonstrated |
| --- | --- |
| Programming | Python 3.6, object-oriented design, enums, modular pipeline stages |
| OCR | Tesseract, `tesserocr`, JPEG/PNG document processing |
| NLP | Stanza, tokenization, MWT expansion, POS tagging, lemmatization, dependency parsing |
| Languages | English and German keyword vocabularies and language-specific NLP models |
| CLI | Python `argparse`, Poetry entry-point packaging, human-readable and JSON output |
| Architecture | Stage-based pipeline, file-system traversal, batch processing, separation of extraction strategies |
| Containers | Docker multi-stage builds, NVIDIA L4T runtime, NVIDIA Jetson-compatible deployment |
| Embedded/edge | Resource-aware deployment on NVIDIA Jetson Nano with JetPack 4.5 |
| Developer environment | VS Code Dev Containers and Docker-from-Docker |
| Dependency management | Poetry and a pinned dependency lock file |
| CI/CD | GitHub Actions workflow for Docker image build and publication to GitHub Container Registry |

## Interview-Relevant Skills Demonstrated

An interviewer could use this repository to discuss the following engineering areas:

- **Applied OCR integration:** combining Tesseract with image input handling and robust OCR text normalization before downstream NLP processing.
- **NLP and linguistic analysis:** using Stanza's language features to associate adjectives or descriptions with body parts instead of relying only on exact strings.
- **Software architecture:** implementing a composable pipeline where OCR, spelling cleanup, extraction, display, and JSON serialization are independent stages.
- **Trade-off analysis:** providing both a lightweight keyword matcher and a more detailed dependency-based extractor, allowing different accuracy and resource requirements.
- **Edge-device engineering:** packaging the application for an NVIDIA Jetson Nano and using preloaded models to avoid downloading them at runtime.
- **Internationalization:** supporting separate English and German vocabularies and Stanza language pipelines.
- **Batch-data processing:** recursively discovering files and producing one consistent structured result per document.
- **DevOps and deployment:** building container images, publishing them to GHCR, and exposing a simple runtime entry point.
- **Reproducible development:** configuring a VS Code development container, Poetry dependencies, and Tesseract system libraries.

### Example Interview Talking Points

- **Challenge:** OCR output contains noisy characters and inconsistent line breaks.  
  **Approach:** add an explicit text-normalization stage that replaces unsupported characters, fixes punctuation spacing, and removes duplicate whitespace.

- **Challenge:** Exact keyword matching is fast but cannot always understand sentence relationships.  
  **Approach:** add a Stanza-based extraction mode that uses lemmas, POS tags, and dependencies to link a clothing part with its color or length.

- **Challenge:** The application must run on an edge device without an interactive setup.  
  **Approach:** ship language models in a Docker image and expose a `--skip-download-models` option for offline or repeatable execution.

- **Challenge:** Users need both human-readable debugging and machine-readable output.  
  **Approach:** retain terminal printing while adding an optional JSON stage keyed by document path.

## Development

### With VSCode Remote Containers

#### Requirements

- Visual Studio Code
- [Remote Containers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
- Docker
- Git

#### Setup

- Clone the project locally
- Open the project in VSCode
- Ctrl/Cmd + Shift + P -> Remote Containers: Reopen in Container
- After the container has been built VSCode will automatically download the project dependencies and download the necessary models: Wait until this step is finished
  ![postCreateCommand](./img/postCreateCommand.png)
- Ctrl/Cmd + Shift + P -> Python: Select interpreter -> Choose the interpreter in `~/.cache/pypoetry/...`
  ![select_interpreter](./img/select_interpreter.png)

### Locally

#### Requirements

- Git
- Python 3.6
- [Poetry](https://python-poetry.org/docs/#installation)
- pkg-config
- libtesseract >=3.04
- libleptonica >=1.71

#### Setup

```sh
# install dependencies
poetry install --no-root

# download models
poetry run python etc/preload-models.py

poetry run python -m ocr_attribute_extraction --help
```

## Acknowledgments

This repo is based on

- [tesserocr](https://github.com/sirfz/tesserocr)
- [Stanza](https://stanfordnlp.github.io/stanza/)

Thanks to the original authors for their work!

## Contact

Please email `mickael.cormier AT iosb.fraunhofer.de` for further questions.

## Scope and Known Limitations

The project is a practical NLP/OCR prototype rather than a production-scale, model-evaluated platform. In particular:

- extraction quality depends on OCR quality and language coverage;
- keyword-based matching can miss synonyms, context, and complex phrasing;
- Stanza model downloads require internet access unless models are preloaded;
- attributes are rule-based rather than learned from a fully labeled training pipeline;
- no automated test suite or benchmark dataset is included in the repository structure.

Useful future work would include adding unit and integration tests, formal OCR/NLP accuracy benchmarks, confidence scores, broader language support, and model/container size optimization for edge deployment.

## Repository Structure

```text
ocr_attribute_extraction/
  cli.py                         # CLI parsing and pipeline configuration
  pipeline.py                    # Sequential stage execution
  dir_iterator_stage.py          # File/directory discovery
  ocr_stage.py                   # Tesseract OCR integration
  spell_correction_stage.py      # OCR text normalization
  simple_attribute_extraction_stage.py
                                 # Keyword and word-sequence extraction
  advanced_attribute_extraction_stage.py
                                 # Stanza-based linguistic extraction
  attribute_name.py              # Attribute schema and language vocabularies
  document.py                    # Document text and attribute state
  json_output_stage.py           # Structured JSON export
  print_stage.py                 # Human-readable stderr output
Dockerfile                       # Jetson/L4T runtime container image
.github/workflows/docker.yaml     # Docker build and GHCR publication
.devcontainer/                   # Reproducible VS Code development container
etc/preload-models.py            # English and German Stanza model preload
```

## NVIDIA Jetson Nano: Hardware Role

The NVIDIA Jetson Nano is the edge-computing platform targeted by this project. Its role is to run the OCR and attribute-extraction workflow locally, close to the source of the input images, instead of requiring every document to be sent to a cloud server.

- **Compact embedded platform:** the Jetson Nano combines a low-power ARM-based computer, 128-core NVIDIA Maxwell GPU, and a small footprint suitable for laboratory or demonstration deployments.
- **Edge inference:** it enables local processing of image documents, which can reduce network dependence, latency, and recurring cloud-processing costs.
- **NVIDIA acceleration:** the container uses NVIDIA L4T and Docker's NVIDIA runtime, allowing the application to run in a Jetson-compatible environment rather than relying on a generic x86 deployment.
- **Offline or constrained operation:** Stanza language models can be preloaded into the container, and runtime model downloads can be disabled with `--skip-download-models`. This is valuable where internet access is limited or where startup behavior must be reproducible.
- **Integrated application deployment:** Docker packages the Python application, Tesseract libraries, OCR data, and prepared NLP models so the device does not need the full development toolchain at runtime.
- **Practical batch or local use:** a directory of images can be mounted into the container and processed on the device, with human-readable results written to stderr and structured JSON written to a mounted volume.

### What the Hardware Contributes

The Jetson Nano makes this project representative of an **edge AI deployment**, where engineering decisions must account for device architecture, memory, CPU/GPU resources, startup time, model size, and power consumption. The hardware is particularly useful for demonstrating that an OCR/NLP pipeline can be containerized and operated outside a conventional workstation or cloud environment.

The implementation is therefore valuable as a laboratory prototype for scenarios such as local document processing, isolated test environments, field demonstrations, or embedded systems. The 2 GB Jetson Nano variant should be considered for throughput and memory planning; the project does not claim real-time performance or high-volume enterprise processing.

### Interview-Relevant Edge-Device Experience

This repository demonstrates the following experience with embedded deployment:

- targeting a resource-constrained **ARM/Linux** platform,
- building and running applications in an **NVIDIA Jetson container stack**,
- using JetPack/L4T-compatible runtime components,
- separating build dependencies from the runtime image with a multi-stage Docker build,
- preloading models to reduce runtime network and startup dependencies,
- mounting host directories for input and result volumes,
- designing for local privacy, reduced network transfer, and offline operation,
- understanding the trade-off between richer Stanza-based extraction and simpler, lower-resource keyword matching.

### How to Embed and Configure the Application on Jetson Nano

The repository is delivered as an executable Docker container rather than as a collection of files that must be installed directly on the operating system. Embedding the pipeline on a Jetson Nano generally means three steps:

1. prepare Jetson Linux and Docker,
2. build or pull the ARM-compatible container image, and
3. mount an input directory and run the container with the required language and extraction options.

#### 1. Prepare the Jetson

Install a JetPack 4.5-compatible NVIDIA Jetson environment and verify that Docker and the NVIDIA container runtime are available. A current Jetson deployment should also verify the repository's legacy dependencies because the project targets Python 3.6 and Stanza 1.3-era releases.

```sh
sudo docker info
sudo docker run --rm --runtime nvidia nvidia/cuda:10.2-base-ubuntu18.04 nvidia-smi
```

The exact CUDA compatibility image above is only a runtime check and may not match every Jetson setup. For this project, the most important checks are that Docker can start, the NVIDIA runtime is registered, and the Jetson can execute the selected L4T base image.

#### 2. Build the Container on the Jetson

If the public image is unavailable or source changes are required, clone the repository on the Jetson and build the image locally:

```sh
git clone <repository-url>
cd Copy-of-IW276WS21-P19
sudo docker build -t oae:jetson .
```

The Dockerfile uses a two-stage process:

- the builder stage installs Python dependencies and downloads English and German Stanza resources;
- the runtime stage starts from `nvcr.io/nvidia/l4t-pytorch:r32.5.0-pth1.7-py3`, installs Tesseract libraries, copies the preloaded models, and packages the Python application.

The Tesseract and Stanza stages do not need to be downloaded or configured separately when the image has been built successfully. The image should be retained on the Jetson or in a registry if the device has restricted or no internet access.

For supported architectures, an image can also be built and pushed from a build workstation and then pulled on the Jetson:

```sh
sudo docker pull ghcr.io/iw276/iw276ws21-p19:master
```

Only use a prebuilt image from a trusted registry and confirm that its architecture and JetPack/L4T compatibility match the device.

#### 3. Mount Data and Configure the Run

Create input and output directories on the Jetson:

```sh
mkdir -p ~/ocr-input ~/ocr-output
```

Copy JPEG or PNG files into `~/ocr-input`, then start the container:

```sh
sudo docker run --rm --runtime nvidia \
  -v ~/ocr-input:/data/input:ro \
  -v ~/ocr-output:/data/output \
  oae:jetson \
  --skip-download-models \
  --language en \
  --extraction-method complex \
  --json /data/output/results.json \
  /data/input
```

The arguments have the following configuration roles:

| Option | Purpose |
| --- | --- |
| `--runtime nvidia` | Registers the NVIDIA container runtime for the Jetson L4T environment. |
| `-v ~/ocr-input:/data/input:ro` | Makes local images available inside the container as read-only data. |
| `-v ~/ocr-output:/data/output` | Persists JSON or other output files outside the container. |
| `--language en` or `--language de` | Selects the matching Stanza and keyword configuration. |
| `--extraction-method simple` | Uses faster ordered keyword matching with less linguistic processing. |
| `--extraction-method complex` | Uses Stanza POS, lemma, and dependency analysis for more contextual extraction. |
| `--skip-download-models` | Avoids runtime network model downloads; the models must already be in the image. |
| `--json /data/output/results.json` | Stores structured output in the mounted output directory. |

#### 4. Validate the Deployment

First run one known image and inspect both stderr and JSON output:

```sh
sudo docker run --rm --runtime nvidia \
  -v ~/ocr-input:/data/input:ro \
  -v ~/ocr-output:/data/output \
  oae:jetson \
  --skip-download-models \
  --language en \
  --json /data/output/results.json \
  /data/input/example.jpg

cat ~/ocr-output/results.json
```

Confirm that:

- the container starts and reaches the OCR stage,
- all output attributes exist as `1`, `0`, or `-1`,
- the selected language matches the document text,
- JSON is written to the mounted host directory,
- memory and temperature remain stable during batch processing, and
- the container does not attempt to download models at startup.

#### Model, Storage, and Startup Configuration

During the build, `etc/preload-models.py` downloads both Stanza language resources. The Dockerfile copies these resources into the runtime image. On a Jetson with limited storage or bandwidth, deployment options can include:

- preloading only one language if German or English-only processing is sufficient;
- increasing swap or storage for model build time;
- using a persistent Docker volume or host bind mount for input and output data;
- keeping the image rather than rebuilding it on every device;
- choosing `simple` extraction for lower startup and processing overhead.

The repository currently invokes Tesseract and Stanza in CPU-oriented application stages. The container runtime alone does not guarantee GPU acceleration for every library. Device-specific profiling is needed before describing this as real-time or high-throughput inference.

#### Deployment Considerations

For a production-style Jetson installation, a developer may also add:

- a systemd service or Docker Compose definition for automatic startup;
- a fixed local file or API ingestion directory;
- log rotation for repeated batch jobs;
- resource and temperature monitoring;
- model and image version labels;
- container health checks;
- a retry or fallback policy for unreadable images;
- automated validation against a representative document dataset.

These mechanisms are beyond the current code, but they are natural next steps for turning the demonstration container into a robust Jetson appliance.
