# Serialize List to JSON

An iOS shortcut that turns a list into a single text value containing a JSON array. Use the result as the body of an HTTP request. The shortcut uses built-in Apple Shortcuts actions and runs on your device.

## Install

[Download the signed shortcut](https://raw.githubusercontent.com/zeroamplitude/ios-shortcuts-serialize-list-to-json/main/Serialize%20List%20to%20JSON.shortcut). On your iPhone, open the download in **Files** and tap **Add Shortcut**.

## Send a list in a request

1. In your own shortcut, add **Run Shortcut** after the action that creates your list. Choose **Serialize List to JSON** and set its **Input** to your list.
2. Add **Get Contents of URL**, enter your API endpoint, and choose the HTTP method your endpoint expects, such as **POST**.
3. Set **Request Body** to **File**. For the file, select **Shortcut Result** from step 1. Under **Headers**, set `Content-Type` to `application/json`.

The **File** setting sends the serialized text directly as the request body.

## Examples

| Items in the input list | Returned JSON text |
| --- | --- |
| Empty list | `[]` |
| One text item, `apple` | `["apple"]` |
| Text `007`, number `7`, Boolean `false` | `["007",7,false]` |
| Text `say "hi"` and a dictionary with a numeric `id` | `["say \"hi\"",{"id":42}]` |

The shortcut preserves item order and duplicates. Shortcuts handles JSON escaping for quotes, backslashes, and line breaks. Eight sample lists were verified on an iOS 26.3 simulator, including a dictionary containing a nested array.

## Workflow source

The editable file is a plain XML property list. [View the workflow source](<src/Serialize List to JSON.wflow>).

After editing the source, use the Shortcuts command-line tool on macOS to sign a new importable file.

```sh
shortcuts sign --mode anyone \
  --input "src/Serialize List to JSON.wflow" \
  --output "Serialize List to JSON.shortcut"
```
