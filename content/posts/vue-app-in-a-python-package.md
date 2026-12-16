+++
title = "Shipping a Vue App Inside a Python Package"
authors = ["Fabian Clemenz"]
description = "How to put a built frontend into a wheel, so that pip install is enough and nobody needs Node. With the checks that keep it working"
tags = ["python", "vue", "vite", "packaging", "hatchling", "wheel", "erdify-studio"]
categories = ["programming"]
series = ["erdify"]
slug = "vue-app-in-a-python-package"
date = 2026-12-08T10:15:00+01:00
draft = false
+++
#### *or: pip install, and please no npm*

[erdify-studio](/posts/erdify-studio/) is a Python command line tool with a drag and drop canvas in the browser. The canvas is a Vue app. The people who use it are Python developers, and I don't want to explain to them why they need Node for a Python package.

The good news: they don't. A built frontend is just a handful of static files, and a Python package can contain any files you like. There are a few traps on the way, though.

## The idea

1. Vite builds the frontend **into** the Python package.
2. The wheel includes these files.
3. The Python process serves them on `127.0.0.1`.

Node is only needed by us and in CI. The project looks like this:

```text
├── frontend/              # Vue, Vite, TypeScript
├── src/demo_app/
│   ├── __init__.py
│   └── _static/           # created by Vite, not in git
└── pyproject.toml
```

## Step 1: Build into the package

In the `vite.config.ts`:

```typescript
import { fileURLToPath } from "node:url";

import vue from "@vitejs/plugin-vue";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [vue()],
  base: "./",
  build: {
    outDir: fileURLToPath(new URL("../src/demo_app/_static", import.meta.url)),
    emptyOutDir: true,
  },
});
```

* `outDir` points into the Python package.
* `emptyOutDir` has to be set explicitly, because Vite doesn't empty a folder outside of its own root by default.
* `base: "./"` creates relative paths, so the app doesn't care under which URL it's served.

## Step 2: Get it into the wheel

This is the trap. The build output doesn't belong into git, so `_static/` is in the `.gitignore`. But [hatchling](https://hatch.pypa.io/) respects the `.gitignore` as well. I built a small demo package to show the result:

```text
demo_app/__init__.py
demo_app-0.1.0.dist-info/METADATA
demo_app-0.1.0.dist-info/WHEEL
demo_app-0.1.0.dist-info/RECORD
```

The frontend is missing, and there was no error and no warning. On your machine everything works, because the files are there. Your users get a blank page.

The solution is `artifacts`, which includes files even though git ignores them:

```toml
[tool.hatch.build.targets.wheel]
packages = ["src/demo_app"]
artifacts = ["src/demo_app/_static/"]

[tool.hatch.build.targets.sdist]
artifacts = ["src/demo_app/_static/"]
```

Now they are included:

```text
demo_app/__init__.py
demo_app/_static/index.html
demo_app/_static/assets/app.js
```

The `sdist` needs the setting too, because `uv build` creates the wheel from the sdist. If the files are missing there, they are missing in the wheel.

## Step 3: Find the files at runtime

```python
from pathlib import Path

STATIC_DIR = Path(__file__).parent / "_static"
```

After that, any web server will do. erdify-studio uses the one from the standard library.

## Step 4: Don't trust, check the wheel

Since a missing frontend doesn't cause an error, we have to create one. This small script looks into the finished wheel:

```python
import sys
import zipfile
from pathlib import Path

wheel = next(Path("dist").glob("*.whl"))
names = zipfile.ZipFile(wheel).namelist()

if "demo_app/_static/index.html" not in names:
    sys.exit(f"{wheel.name}: the frontend is missing, build it first")
```

It runs in CI and before every release. In addition, CI installs the wheel into an empty environment **without Node** on the path and starts the command. That's the closest you can get to what your users do.

## Step 5: Nothing from the network

A local tool should also work on a train. And nobody expects a tool running on `127.0.0.1` to contact foreign servers. But frontend packages sometimes do that without telling you: fonts come from a CDN, and an icon library may load missing icons from its API.

So another script searches the build output for external URLs and fails if it finds one. Reduced to the essentials:

```python
import re
import sys
from pathlib import Path

ALLOWED = {"http://www.w3.org/2000/svg"}  # a namespace, never fetched
URL = re.compile(r"https?://[\w-]+(?:\.[\w-]+)+[^\s\"'`()<>\\]*")

found = {
    f"{path.name}: {url}"
    for path in Path("src/demo_app/_static").rglob("*")
    if path.is_file()
    for url in URL.findall(path.read_text(errors="ignore"))
    if url not in ALLOWED
}

if found:
    sys.exit("\n".join(sorted(found)))
```

Expect to extend the list of allowed URLs a bit. Frameworks mention links in their error messages and license comments, and those are harmless.

Additionally, the page is delivered with a `Content-Security-Policy` that only allows its own files. If something slips through the check, the browser blocks it.

## Two more things

**Local doesn't mean private.** Any website you have open in your browser can try to send requests to `127.0.0.1`. If your server can write files, protect it. erdify-studio creates a random token at each start and checks the `Host` and `Origin` headers.

**Licenses.** With the bundle, you also distribute the code of Vue and all other packages in it. Most licenses, MIT included, require you to ship the license text. A small Vite plugin collects them into a text file during our build.

## Was it worth it?

The price is a second toolchain in the repository and a longer CI run. In return, this is the entire installation:

```bash
uvx erdify-studio ./src
```

For a tool that people should just try out, I'd do it the same way again. If your interface is only a form and a table, server-rendered HTML is less work.

## Conclusion

Build into the package, tell hatchling about it, and check the finished wheel instead of trusting it. The complete setup is on [GitHub](https://github.com/devsuit-berlin/erdify-studio).
