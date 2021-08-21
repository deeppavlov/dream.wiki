## Service directory structure
```
data/
FOLDER_FOR_LOCAL_PYTHON_MODULES/
tests/
Dockerfile 
README.md 
requirements.txt
server.py
test.py
test.sh
```

## data
A directory for small text files

## FOLDER_FOR_LOCAL_PYTHON_MODULES
A directory for local python modules e.g. utils.py, model.py and etc

## tests
A directory consists of`*_in.json` and `*_out.json` files for testing.

## Dockerfile
Use .dockerignore if it needs. Use ADD instead of wget/curl except in some cases it is preferred to use the RUN instruction over ADD to download a package using curl or wget, extract it, and then remove the original file in a single step, reducing the number of layers. 
Try to optimize your Dockerfile to speed up the build. Reorder dockerfile directives to reduce the number of unhashed changes for rebuilds 

## README.md 
Describe purposes of service and resource consumptions (RAM for CPU and GPU) and average executed time for both.

## requirements.txt 
minimum required set of required dependencies with versions

# server.py
```python
#!/usr/bin/env python
# basic import
import logging
import time
import os
import random
...

# external import
....

# local modules import
...

import test_server

ignore_logger("root")

sentry_sdk.init(os.getenv("SENTRY_DSN"))
SERVICE_NAME = os.getenv("SERVICE_NAME")
SERVICE_PORT = int(os.getenv("SERVICE_PORT"))
RANDOM_SEED = int(os.getenv("RANDOM_SEED", 2718))

logging.basicConfig(format="%(asctime)s - %(pathname)s - %(lineno)d - %(levelname)s - %(message)s", level=logging.INFO)
logger = logging.getLogger(__name__)
logging.getLogger("werkzeug").setLevel("WARNING")
# init code
...


def handler(requested_data, random_seed=None):
    st_time = time.time()
    random_seed = requested_data.get("random_seed", random_seed)  # for tests
    # get data from requested_data
    ...
    responses = []
    for (...) in zip(...): # iteration per dialog if batch is not needed
        try:
            # for tests
            if random_seed:
                random.seed(int(random_seed))
            # code
            ....
            responses.append(...)
        except Exception as exc:
            sentry_sdk.capture_exception(exc)
            logger.exception(exc)
            responses.append(...)

    total_time = time.time() - st_time
    logger.info(f"{SERVICE_NAME} exec time = {total_time:.3f}s")
    return responses


try:
    test_server.run_test(handler)
    logger.info("test query processed")
except Exception as exc:
    sentry_sdk.capture_exception(exc)
    logger.exception(exc)
    raise exc

logger.info(f"{SERVICE_NAME} is loaded and ready")


@app.route("/respond", methods=["POST"])
def respond():
    # import common.test_utils as t_utils; t_utils.save_to_test(request.json,"tests/lets_talk_in.json",indent=4)  # TEST
    # responses = handler(request.json, RANDOM_SEED)  # TEST
    # import common.test_utils as t_utils; t_utils.save_to_test(responses,"tests/lets_talk_out.json",indent=4)  # TEST
    responses = handler(request.json)
    return jsonify(responses)


if __name__ == "__main__":
    app.run(debug=False, host="0.0.0.0", port=SERVICE_PORT)


```