If you're a Poetry advocate for environment management over conda and have an Apple Silicon Mac, run the following commands to add Tensorflow's dependencies to your project:

```sh
poetry add tensorflow-macos@~2.9 --platform darwin
poetry add tensorflow-metal@~0.5 --platform darwin
poetry add tensorflow@~2.9 --platform linux
```

Then your `pyproject.toml` file should look something like

```toml
[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"

[tool.poetry]
name = "my_package"
version = "0.0.1"
description = "Some project with Tensorflow"
authors = ["author_name"]
readme = "README.md"

[tool.poetry.dependencies]
python = "~3.10"
tensorflow-macos = {version = "~2.9", platform = "darwin"}
tensorflow-metal = {version = "~0.5", platform = "darwin"}
tensorflow = {version = "~2.9", platform = "linux"}
```

Check the **Releases** heading under https://developer.apple.com/metal/tensorflow-plugin/ to see which combination of `tensorflow-macos` and `tensorflow-metal` are supported.

Thanks to https://github.com/tensorflow/tensorflow/issues/56921#issuecomment-1371082417 for simplifying this.
