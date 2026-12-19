# Human ID Collision Tester

A real-time JavaScript experiment to test human-readable ID collisions.

Generate human-readable identifiers, track unique values, and discover when the first duplicate occurs.

## Features

- Real-time human-readable ID generation.
- Automatic duplicate detection.
- Highlights both original and repeated IDs.
- Animated collision indicators.
- Live generation statistics.
- Unique ID counter.
- Elapsed time tracking.
- Start, pause, resume, and reset controls.
- Responsive interface.
- No build tools or installation required.

## Demo

Open `index.html` in your browser.

An internet connection is required to load the `human-id` library from jsDelivr.

## How It Works

The application generates IDs using [`human-id`](https://www.npmjs.com/package/human-id).

Every generated identifier is stored in a JavaScript `Map`.

When an identifier already exists, the application:

1. Detects the duplicate.
2. Retrieves its original generation position.
3. Highlights the original occurrence.
4. Highlights the repeated occurrence.
5. Displays collision information.
6. Stops the generation process.

## Technology

- HTML5
- CSS3
- JavaScript (ES Modules)
- human-id
- jsDelivr

## Run Locally

Clone the repository:

```bash
git clone https://github.com/tenedev/human-id-collision-tester.git
cd human-id-collision-tester
```

Open `index.html` in your browser.

Alternatively, serve it using a local HTTP server.

## Disclaimer

This project is an experimental tool for observing ID collision behaviour.

It is not a cryptographic security benchmark or a guarantee of identifier uniqueness.

Actual collision behaviour depends on the generator's implementation and randomness.
