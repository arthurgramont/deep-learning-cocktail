# Deep Learning Cocktail

Deep learning labs, and a "smart cocktail shaker" that recognizes a fruit or vegetable from the webcam and suggests a cocktail recipe.

## Smart shaker (`shaker_ia/`)

- `train_cocktail.ipynb` trains an image classifier based on MobileNetV3 Small, with PyTorch, on 36 ingredient classes.
- `frontend/` runs the exported ONNX model in the browser with ONNX Runtime Web.
- `app_cocktail.py` is a FastAPI service that runs the same model on the server, through `POST /predict`.

The training images are not included. The notebook expects them in `dataset/train`, `dataset/validation` and `dataset/test`.

## Labs (`tps_cours/`)

| File | Topic |
|---|---|
| `torch.ipynb` | PyTorch basics |
| `iris.ipynb`, `titanic.ipynb` | Classification on tabular data |
| `mnist.ipynb`, `cifar10.ipynb`, `resnet.ipynb` | Image classification |
| `app.py`, `frontend_mnist/` | Serving the MNIST model with FastAPI and in the browser |

## Getting started

Run the shaker in the browser:

```bash
cd shaker_ia/frontend
python3 -m http.server 8080
```

Then open <http://localhost:8080> and allow the webcam.

Run the API with Docker, from the repository root:

```bash
docker build -f shaker_ia/Dockerfile -t shaker-ia .
docker run -p 8000:8000 shaker-ia
```

To run the notebooks, install the dependencies with `pip install -r requirements.txt`, then open them in Jupyter.

## Stack

Python, PyTorch, scikit-learn, ONNX Runtime, FastAPI, Docker, JavaScript.
