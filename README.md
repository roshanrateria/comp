# Weather CLI

A small command-line weather lookup program in C, stored in the single file `weather final.c`. It prompts for a location, requests current weather data from the OpenWeatherMap API over HTTP using libcurl, parses the JSON response with Jansson, and prints temperature in kelvin, humidity as a percentage, and wind speed in metres per second.

Despite the file name, the code contains no forecast model and no interface beyond the terminal prompt; it performs a single current-weather lookup and prints three values.

## Features

- Prompts for a location name at runtime.
- Builds an OpenWeatherMap current-weather request for that location.
- Fetches the response with libcurl.
- Parses JSON with Jansson and attempts to extract `main.temp`, `main.humidity`, and `wind.speed`.
- Prints temperature (K), humidity (%), and wind speed (m/s).

## Tech Stack

- C
- libcurl for HTTP requests
- Jansson for JSON parsing

## How It Works

1. Initializes a libcurl easy handle.
2. Reads a location into a 128-byte buffer and strips the trailing newline.
3. Formats the endpoint `http://api.openweathermap.org/data/2.5/weather?q=<location>&appid=<key>`.
4. Performs the request into a 4096-byte response buffer.
5. Parses the buffer with `json_loads` and extracts the three numeric fields.
6. Prints the values, then releases the JSON document and the curl handle.

## Configuration

An OpenWeatherMap API key is required. The key is currently hardcoded in the `API_KEY` macro in the source; its value is deliberately not reproduced in this README. Before publishing or reusing the code, revoke or rotate that key and load the key from an environment variable instead.

## Getting Started

Prerequisites:

- A C compiler.
- The libcurl development files.
- The Jansson development files.
- An OpenWeatherMap API key.

Build status: the source references libcurl and Jansson types and functions but does not include `<curl/curl.h>` or `<jansson.h>`, and it uses `json_t` before any declaration. As committed, the file will not compile. Add the missing includes and link against both libraries using your platform's normal build flags.

## Notes and Limitations

- The response buffer is uninitialized and is not explicitly NUL-terminated before `json_loads` is called.
- `fwrite` is passed directly as the libcurl write callback, although its signature does not match `curl_write_callback`.
- `json_object_get` looks up literal top-level keys, so dotted names such as `main.temp` will not resolve to nested values; the extraction step is therefore likely to fail.
- The API endpoint uses plain HTTP rather than HTTPS.
- There are no build files, tests, or license in the repository.
