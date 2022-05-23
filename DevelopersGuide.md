# Pre-Reqs
## Environment

| Item           | Requirements                                          | Comments                                                     |
| -------------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| OS             | Debian-based distribution, e.g., Ubuntu or Windows 10 | This version was tested on Ubuntu 18.04 under WSL2 on Windows 11 and Windows 10. |
| Python         | v3.9+                                                 | This version was tested on OS with Python 3.9.               |
| Docker         | v20+                                                  | This version was tested with Docker v20.10.7 (64-bit).       |
| Docker-Compose | v1.29.2                                               | This version was tested with Docker-Compose v1.29.2.         |

## Python Modules

| Item | Requirements | Comments                                  |
| ---- | ------------ | ----------------------------------------- |
| lxml | v4.6.3       | This version was tested with lxml v4.6.3. |

## Dev Tools
1. Download [VS Code](https://code.visualstudio.com/)
2. Download and install [DF Designer](https://marketplace.visualstudio.com/items?itemName=deeppavlov.vscode-dd-idde) (for editing DFF Skills)

# Make Your Own Dream-based AI Assistant
1. Fork [github.com/deepmipt/dream](https://github.com/deepmipt/dream)
2. Clone it to your PC/Mac
3. Create your branch from ```main```
1. Copy existing distribution (```assistant_dists/dream```) to your own folder in ```assistant_dists/YOUR_DIST_NAME_HERE```

# Create Your Custom DFF Skill
1. Run this command to make sure your DFF Skill will run locally on your PC/Mac while the rest would continue working through Dream Proxy: ```python utils/create_local_yml.py -s dff-template-skill -s convers-evaluation-selector```
2. Go to ```skills/dff-template-skill/scenario/main.py```
3. Edit it manually or use our DF Designer (extension for VS Code)

# Build & Run Your Distribution
2. Run this: ```docker-compose -f docker-compose.yml -f local.yml up -d --build```

# Debug Your Custom DFF Skill
1. Talk to your distribution in console/terminal: ```docker-compose -f docker-compose.yml -f local.yml exec agent python -m deeppavlov_agent.run```
2. Look for logs of your Custom DFF Skill: ```docker-compose -f docker-compose.yml -f local.yml logs -f dff-template-skill```

# Check Tests For Your Custom DFF Skill
1. Use this command to run tests: ```docker-compose -f docker-compose.yml -f local.yml exec dff-template-skill bash test.sh```
