# Storing-Machine
A machine that stores information in the form of texts.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Store this information, machine!" \
  | uvx storing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install storing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
storing-machine -a multilogue.txt
```
Or:
```bash
storing-machine multilogue.txt > response.txt
```
Or:
```bash
storing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import storing_machine
```
