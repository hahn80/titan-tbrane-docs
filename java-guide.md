# Using tbrane from Java

Java starts a Python server and sends it jobs. Models stay in memory in Python, and Java refers to them by a text id. This guide covers:

1. [Start the jpy server](#1-start-the-jpy-server)
2. [Download a model](#2-download-a-model)
3. [Load a model](#3-load-a-model)
4. [Convert text to vectors](#4-convert-text-to-vectors)
5. [Convert images to vectors](#5-convert-images-to-vectors)
6. [Rerank passages](#6-rerank-passages)
7. [Split a text into chunks](#7-split-a-text-into-chunks)
8. [Errors and common problems](#8-errors-and-common-problems)

The examples use models in `/models`. Replace it with your own folder.

## 1. Start the jpy server

### What you need

- Java 21 or newer
- Python 3.10 or newer with the `titan-tbrane` wheel installed
- The Java library `jpy-bridge`:

```xml
<dependency>
    <groupId>com.titan</groupId>
    <artifactId>jpy-bridge</artifactId>
    <version>1.0.7</version>
</dependency>
```

### The Python script

Save this as `tbrane_server.py`. Java passes the address to listen on as the first argument.

```python
import sys

from titan.tbrane.bridge import serve

serve(sys.argv[1])
```

### Option A: Java starts Python

This is the usual way. Java starts the script, restarts it if it crashes, and stops it at the end.

```java
import com.titan.jpy.core.BridgePeer;
import com.titan.jpy.core.JobService;

import java.util.Map;

public class TbraneExample {

    public static void main(String[] args) throws Exception {
        try (BridgePeer peer = BridgePeer.uds("/tmp/tbrane.sock")
                .withPythonBinary("python")
                .requireHello()) {

            peer.start("tbrane_server.py", 30_000);                  // wait up to 30 s for Python
            JobService tbrane = peer.service("tbrane", 300_000);     // each call may take up to 5 min

            Map<String, Object> kwargs = Map.of("name", "Titan");
            System.out.println(tbrane.run("testing", "welcome", kwargs));
        }
    }
}
```

- `withPythonBinary` takes the Python that has tbrane installed, for example `/opt/venv/bin/python`.
- Use a different socket path for each server on the same machine.
- Create one `peer` and one `tbrane` when your application starts, and share them between threads.

### Option B: connect to a running server (Me to test in Python! Ignore it!)

Start Python yourself:

```bash
python -m titan.tbrane.bridge uds:/tmp/tbrane.sock
```

Then replace `peer.start(...)` with `peer.connect()`. Java then neither restarts nor stops Python.

To use a TCP port instead of a socket file, pass `tcp:5555` instead and use `BridgePeer.tcp(5555)` in Java. The server only accepts connections from the same machine.

### How a call works

Every call has a task, an action, and the arguments of the action, called `kwargs`:

```java
Map<String, Object> kwargs = Map.of("name", "Titan");
Object result = tbrane.run("testing", "welcome", kwargs);
```

- Always write the type `Map<String, Object>`, because `run` accepts no other. `var` would not work here.
- An action without arguments gets an empty map: `Map.of()`.
- `Map.of` takes up to 10 arguments and no `null`. Leave out an optional argument instead of sending `null`. For more arguments, or when some depend on a condition, use `MapBuilder` from jpy:

```java
Map<String, Object> kwargs = MapBuilder.create(kw -> {     // com.titan.jpy.builder.MapBuilder
    kw.put("model", model);
    kw.put("texts", texts);
    if (maxLength > 0) {
        kw.put("max_length", maxLength);
    }
}).build();
```

The examples below use the `tbrane` object from above, plus `java.util.List` and `java.util.Map`.

## 2. Download a model

tbrane reads models from a folder on the machine where Python runs. Skip this step if the folder is already there. Otherwise, download the model from Hugging Face first:

```java
JobService downloads = peer.service("tbrane", 3_600_000);     // a big model can take long

Map<String, Object> kwargs = Map.of(
        "repo", "minishlab/potion-base-8M",                   // owner/model on huggingface.co
        "models_folder", "/models");                          // must exist
String folder = (String) downloads.run("downloading", "download_hf_model", kwargs);

String model = "static:" + folder;                            // static:/models/potion-base-8M
```

The result is the path of the new folder. Put the protocol of the model before it to get the model id for all other calls, for example:

```java
Map<String, Object> loadKwargs = Map.of("model", model);
tbrane.run("modeling", "load", loadKwargs);

Map<String, Object> textKwargs = Map.of(
        "model", model,
        "texts", List.of("The panda is a bear."));
Object vectors = tbrane.run("transforming", "text_to_vector", textKwargs);
```

These models work with the examples in this guide:

| `repo` | Protocol |
|---|---|
| `minishlab/potion-base-8M` | `static` |
| `BAAI/bge-base-en-v1.5` | `transformer` |
| `unum-cloud/uform3-image-text-multilingual-base` | `text_image` |
| `BAAI/bge-reranker-v2-m3` | `reranker` |

- You can call this every time your application starts. Files that are already there are checked and kept, but this needs the internet. Without it, use the folder directly.
- Every file is checked. If a download fails, call it again: finished files are kept.
- Only files that tbrane can read are downloaded. A model without `.safetensors` files gives an error.

| Argument | Meaning |
|---|---|
| `repo` | `owner/model`, as in the address on huggingface.co |
| `models_folder` | Optional if Python has the environment variable `TBRANE_MODELS`. The folder for all models. |
| `name` | Optional. Another name for the new folder. |
| `token` | Optional, for private models and those with terms to accept. By default, the environment variable `HF_TOKEN` of Python. |

The other arguments are in [downloading](features/downloading.md).

## 3. Load a model

You tell tbrane which model to use with a **model id**. It has two parts, joined by a colon:

```text
protocol:/path/to/saved/model

static:/models/potion-base-8M
└─┬──┘ └─────────┬──────────┘
protocol    folder of the saved model
```

- **Protocol:** the kind of model. It tells tbrane how to read the files, so it must fit the model. Choose it from the table below.
- **Path:** the folder where the model is saved, on the machine where Python runs. It is the folder that holds `config.json` and the `.safetensors` files, not one of these files. It must be a full path that starts with `/`.

If you downloaded the model as in [section 2](#2-download-a-model), the returned `folder` is this path, so the id is `"static:" + folder`.

Options such as `max_length` are separate arguments, never part of the id.

| Protocol | Use | Example |
|---|---|---|
| `static` | Text to vectors, small and fast | `static:/models/potion-base-8M` |
| `transformer` | Text to vectors, more accurate | `transformer:/models/bge-base-en-v1.5` |
| `text_image` | Texts and images to comparable vectors | `text_image:/models/uform3-image-text-multilingual-base` |
| `reranker` | Scores passages against a query | `reranker:/models/bge-reranker-v2-m3` |

Chunking can also use a model in Ollama, such as `ollama:bge-m3`, see [section 7](#7-split-a-text-into-chunks). Ollama manages those models itself, so the actions below are not for them.

To load a model, pass its id as `model`:

```java
Map<String, Object> kwargs = Map.of("model", "static:/models/potion-base-8M");
Map<?, ?> info = (Map<?, ?>) tbrane.run("modeling", "load", kwargs);

System.out.println(info);    // model, protocol, and dimension (the vector length, not for rerankers)
```

Loading first is optional, because the first call that uses a model loads it. Do it when your application starts, so that the first user doesn't have to wait.

The model stays in memory until you unload it:

```java
Object inMemory = tbrane.run("modeling", "loaded", Map.of());       // list of model ids

Map<String, Object> kwargs = Map.of("model", "static:/models/potion-base-8M");
Object removed = tbrane.run("modeling", "unload", kwargs);          // true if it was in memory

Object count = tbrane.run("modeling", "unload_all", Map.of());      // how many were removed
```

- Use exactly the same id everywhere.
- An id stays valid after Python restarts. The next call loads the model again.

## 4. Convert text to vectors

```java
Map<String, Object> kwargs = Map.of(
        "model", "static:/models/potion-base-8M",
        "texts", List.of("The panda is a bear.", "Hà Nội là thủ đô của Việt Nam."));

@SuppressWarnings("unchecked")
List<List<Double>> vectors =
        (List<List<Double>>) tbrane.run("transforming", "text_to_vector", kwargs);

System.out.println(vectors.size());           // 2, one vector per text
System.out.println(vectors.get(0).size());    // 256, the dimension of this model
```

- The vectors are in the same order as the texts.
- Send many texts in one call. This is faster than one call per text.
- `static` models ignore everything after the first 512 tokens. [Split long texts](#7-split-a-text-into-chunks) first, or pass a larger `max_length`.
- `transformer` models have a limit too, often 512 tokens. `max_length` can lower it, but not go above what the model supports.
- `normalize` is optional: `true` scales every vector to length 1. By default, the model decides.
- Some `transformer` models expect a prompt, such as "query: ". Put it in the text yourself.
- Only compare vectors made by the same model.

### Keep the model in memory, or unload it

The first call loads the model into memory, so it takes longer. The model then stays there, and later calls with the same id use it right away. This works the same for all models in this guide, except those in Ollama.

tbrane never unloads a model by itself. Your Java application decides how long to keep it:

| Choice | When it fits |
|---|---|
| Keep it, and do nothing | You use the model often. Every call after the first is fast, but the memory stays in use as long as Python runs. |
| Unload it after use | You use the model rarely, or need the memory for another model. The next call has to load it again. |

To unload one model, pass the id that you used in the earlier calls:

```java
String model = "static:/models/potion-base-8M";

Map<String, Object> textKwargs = Map.of(
        "model", model,
        "texts", List.of("The panda is a bear."));
Object first = tbrane.run("transforming", "text_to_vector", textKwargs);     // loads the model
Object second = tbrane.run("transforming", "text_to_vector", textKwargs);    // faster, already in memory

Map<String, Object> unloadKwargs = Map.of("model", model);
tbrane.run("modeling", "unload", unloadKwargs);                              // frees its memory
```

- Other models stay in memory. `unload_all` removes all of them.
- If you have many texts, unload the model after the last call, not after each one.
- Unloading is safe while another thread uses the model. That call finishes first, and then the memory is freed.

## 5. Convert images to vectors

Use a `text_image` model and give the paths of the image files:

```java
String imageModel = "text_image:/models/uform3-image-text-multilingual-base";

Map<String, Object> imageKwargs = Map.of(
        "model", imageModel,
        "image_paths", List.of("/images/red_panda.jpg", "/images/car.jpg"));

@SuppressWarnings("unchecked")
List<List<Double>> images =
        (List<List<Double>>) tbrane.run("transforming", "image_to_vector", imageKwargs);

System.out.println(images.size());            // 2, one vector per image
System.out.println(images.get(0).size());     // 256
```

Python opens the files, so use absolute paths that exist on the machine where Python runs. JPEG, PNG, WebP, BMP and GIF files work. Turn photos upright first, because the rotation stored in a photo is ignored.

The model folder needs the files `text_encoder.safetensors` and `image_encoder.safetensors`. The `.onnx` files cannot be used.

To search images with text, convert the text with the **same model** and compare the vectors:

```java
Map<String, Object> textKwargs = Map.of(
        "model", imageModel,
        "texts", List.of("a photo of a red panda"));

@SuppressWarnings("unchecked")
List<List<Double>> queries =
        (List<List<Double>>) tbrane.run("transforming", "text_to_vector", textKwargs);

for (List<Double> image : images) {
    double dot = 0, a = 0, b = 0;
    for (int i = 0; i < image.size(); i++) {
        double x = image.get(i), y = queries.get(0).get(i);
        dot += x * y;
        a += x * x;
        b += y * y;
    }
    System.out.println(dot / Math.sqrt(a * b));    // cosine similarity, higher is closer
}
```

## 6. Rerank passages

Give one query and several passages. The result is a list of `key` and `score`, best passage first:

```java
List<String> passages = List.of(
        "Phở là món ăn truyền thống của Việt Nam.",
        "Hà Nội là thủ đô của Việt Nam.",
        "Hôm nay trời nắng đẹp.");

Map<String, Object> kwargs = Map.of(
        "model", "reranker:/models/bge-reranker-v2-m3",
        "query", "Thủ đô của Việt Nam là gì?",
        "passages", passages,
        "top_k", 2,
        "normalize", true);

@SuppressWarnings("unchecked")
List<Map<String, Object>> ranked =
        (List<Map<String, Object>>) tbrane.run("reranking", "rerank", kwargs);

for (Map<String, Object> item : ranked) {
    int index = ((Number) item.get("key")).intValue();
    double score = ((Number) item.get("score")).doubleValue();
    System.out.println(index + "  " + score + "  " + passages.get(index));
}
```

| Argument | Meaning |
|---|---|
| `query` | The question or search text |
| `passages` | The texts to compare with the query, or pairs of a key and a text |
| `top_k` | Optional. Return only the best ones. By default, all are returned. |
| `min_score` | Optional. Return only passages with at least this score. With `normalize`, it means the score from 0 to 1. |
| `normalize` | Optional. `true` gives scores from 0 to 1. By default, scores are raw numbers that can be negative. |
| `max_length` | Optional. Longer pairs of query and passage are cut to this many tokens. The default is 512. |

`key` is the position in the list you sent, counted from 0. The order is the same with and without `normalize`.

If your passages have keys, such as database ids, send pairs. The result then holds your keys instead of the positions:

```java
Map<String, Object> kwargs = Map.of(
        "model", "reranker:/models/bge-reranker-v2-m3",
        "query", "Thủ đô của Việt Nam là gì?",
        "passages", List.of(
                List.of("doc-17", "Phở là món ăn truyền thống của Việt Nam."),
                List.of("doc-42", "Hà Nội là thủ đô của Việt Nam.")),
        "min_score", 0.5,
        "normalize", true);

@SuppressWarnings("unchecked")
List<Map<String, Object>> ranked =
        (List<Map<String, Object>>) tbrane.run("reranking", "rerank", kwargs);

System.out.println(ranked.get(0).get("key"));    // doc-42
```

Either all passages have a key, or none. If no passage reaches `min_score`, the list is empty.

Reranking is slower than comparing vectors. For a large collection, find the best 20 to 100 passages with vectors first, then rerank only those.

## 7. Split a text into chunks

A model only reads the first part of a long text, so split it first. The task `chunking` has three actions:

| Action | A new chunk starts | Models |
|---|---|---|
| `semantic_chunk` | Where the topic changes, or when the chunk is full | `static`, `transformer`, `text_image`, `ollama` |
| `sentence_chunk` | When the chunk is full | `static`, `transformer`, `text_image` |
| `slumber_chunk` | Where a language model sees a new topic, or when the chunk is full | `ollama` |

Start with `semantic_chunk` and a `static` model. It is fast, and found the topics best in our tests.

```java
String text = "Pandas live in China. Pandas eat bamboo all day. A panda is a kind of bear. "
        + "The bank raised interest rates. Inflation remains high this year. Investors sold their bonds today.";

Map<String, Object> kwargs = Map.of(
        "model", "static:/models/potion-base-8M",
        "text", text,
        "chunk_size", 256);

@SuppressWarnings("unchecked")
List<String> chunks = (List<String>) tbrane.run("chunking", "semantic_chunk", kwargs);

System.out.println(chunks.size());    // 2, one about pandas and one about banks
```

- Send one text per call.
- Chunks end between sentences. Only a sentence that is too long for a chunk is cut.
- `String.join("", chunks)` gives exactly the original text. Spaces and line breaks stay at the end of a chunk, so call `strip()` before you show one.
- A text without words gives an empty list.

| Argument | Meaning |
|---|---|
| `text` | The text to split |
| `chunk_size` | Optional. The most tokens of a chunk. By default, what the model reads at once. Not for `ollama` models. |
| `window` | Optional, only `semantic_chunk`. How many sentences to compare before and after each possible cut, 3 by default. |
| `threshold` | Optional, only `semantic_chunk`. Cut only where the similarity is below this number, from -1 to 1. By default, it depends on the text. A lower number gives fewer chunks. |

### With a model in Ollama

Put `ollama:` before the name of the model in Ollama:

```java
Map<String, Object> kwargs = Map.of(
        "model", "ollama:bge-m3",
        "text", text,
        "max_characters", 2000);

@SuppressWarnings("unchecked")
List<String> chunks = (List<String>) tbrane.run("chunking", "semantic_chunk", kwargs);
```

`slumber_chunk` is called the same way, with a language model such as `ollama:qwen3:1.7b`. These arguments are only for `ollama` models:

| Argument | Meaning |
|---|---|
| `max_characters` | Optional. The most characters of a chunk, 2048 by default. It replaces `chunk_size`, because Ollama does not count tokens. |
| `host` | Optional. The address of Ollama, `http://localhost:11434` by default. The text is sent there. |
| `timeout` | Optional. Seconds to wait for each answer of Ollama, 60 by default. A long text needs several answers, so the timeout in `peer.service` must be longer. |
| `api_key`, `secret_key` | Optional. For a server that wants signed requests. Give both or neither. |

### From chunks to vectors

Split with the model that makes the vectors. Without `chunk_size`, every chunk then fits in that model:

```java
String model = "transformer:/models/bge-base-en-v1.5";

Map<String, Object> chunkKwargs = Map.of("model", model, "text", text);

@SuppressWarnings("unchecked")
List<String> parts = (List<String>) tbrane.run("chunking", "semantic_chunk", chunkKwargs);

Map<String, Object> textKwargs = Map.of("model", model, "texts", parts);

@SuppressWarnings("unchecked")
List<List<Double>> vectors =        // one vector per chunk
        (List<List<Double>>) tbrane.run("transforming", "text_to_vector", textKwargs);
```

If the model expects a prompt such as "query: ", set `chunk_size` a little lower to leave room for it.

## 8. Errors and common problems

An error in Python arrives in Java as a `BridgeException` with the Python message:

```java
Map<String, Object> kwargs = Map.of("model", "static:/no/such/model");
try {
    tbrane.run("modeling", "load", kwargs);
} catch (com.titan.jpy.BridgeException e) {
    System.out.println(e.getMessage());
}
```

| Problem | What to do |
|---|---|
| Python doesn't start in time | Check that `withPythonBinary` points to the Python with tbrane installed, or raise the timeout in `peer.start`. |
| `Task X not available` or `Action X not available` | Check the spelling of the task or action. |
| `A model id looks like 'protocol:/path/to/model'` | Put the protocol before the path, such as `static:/models/potion-base-8M`. |
| `The path of a model id must start with '/'` | Use the full path. Relative paths and `~` do not work. |
| `Model folder not found` | Check that the path is a folder, not a file, and that it exists on the machine where Python runs. |
| `Unsupported protocol` | The id must start with one of the protocols in section 3. `ollama:` only works in `semantic_chunk` and `slumber_chunk`. |
| A call times out | Load the model when your application starts, or raise the timeout in `peer.service`. |
| `Cannot reach https://huggingface.co` | Check the internet connection of the machine where Python runs. |
| `it does not exist, or it needs a token` | Check the spelling of `repo`. For a private model, or one with terms to accept, pass a `token`. |
| `Cannot reach Ollama` | Check that Ollama runs, and that `host` is right as seen from the machine where Python runs. |
| `Ollama ... refused: 404` | The model is not in Ollama. Download it with `ollama pull`. |
| Python crashes during a call | That call fails and isn't sent again. Java restarts Python, so you can retry the call. |
