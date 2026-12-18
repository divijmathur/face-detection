# Running the browser demo

Serve this directory from localhost or HTTPS. The page loads the existing face-api.min.js bundle directly and expects model files under /models. This repository does not include those files. The page does not use Node, canvas or a native TensorFlow runtime.

Review the origin and version of the browser bundle and models before deploying. The npm dependency check does not cover prebuilt browser files.
