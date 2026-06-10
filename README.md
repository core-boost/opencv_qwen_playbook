## Qwen 2.5 playbook for OpenCV 5.x

### How to build opencv-python whl

```
git clone --recursive https://github.com/opencv/opencv-python.git
cd opencv-python
git -C opencv switch 5.x
git -C opencv_contrib switch 5.x
git -C opencv_extra switch 5.x
git apply 0000-fix-haarcascades-compile-error.diff
OPENCV_PYTHON_SKIP_GIT_COMMANDS=1 pip wheel . --verbose
```

### How to inference Qwen 2.5 on OpenCV 5.x (Please install the Python dependencies yourself)

#### Without KV-cache

```
optimum-cli export onnx --model Qwen2.5-0.5B-Instruct --task causal-lm qwen2.5_instruct_onnx/

python3 qwen_inference.py --model=qwen2.5_instruct_onnx/model.onnx \
                         --tokenizer_path=qwen2.5_instruct_onnx/config.json \
                         --prompt="What is OpenCV?"
```

#### With KV-cache

```
optimum-cli export onnx --model Qwen2.5-0.5B-Instruct --task causal-lm-with-past qwen2.5_instruct_onnx_with_past/

python3 qwen_inference.py --model=qwen2.5_instruct_onnx_with_past/model.onnx \
                         --tokenizer_path=qwen2.5_instruct_onnx_with_past/config.json \
                         --prompt="What is OpenCV?" \
                         --use_kv_cache
```
