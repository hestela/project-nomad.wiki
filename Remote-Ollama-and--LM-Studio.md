As of v1.31.0, you can use either your own ollama or other local AI providers such as LM Studio.  
Using other providers like LM Studio will allow you to access more models and features that Ollama does not support.  
You can also use this feature to run ollama/lm-studio on the same host as your nomad server.  

**NOTE**: if using this feature, model downloads are only supported if you are using Ollama.   

If you try to use llama.cpp, be aware that Nomad will try to load 2 models at once which are the LLM you use for chatting and the embedding model (nomic-embed-text-v1.5). Embedding models require additional flags to be passed to llama.cpp. So llama.cpp may require additional software or settings to get working well.

### Required  steps for non-ollama hosts:
1. you must download model nomic-embed-text-v1.5. For LM-Studio use https://huggingface.co/nomic-ai/nomic-embed-text-v1.5-GGUF

### If you have not used the AI Assistant yet:
1. Go to the easy setup
2. Checkbox ai assistant
3. Checkbox remote ollama
4. Put your openai or ollama server, such as http://ollama-host:11434 or http://lm-studio-machine:1234/
5. click through the rest of easy install and now you should be able to open the ai assistant.

### If you have used the AI Assistant before:
1. Go to AI Assistant in the settings page (ie nomad-server/settings/models) 
2. find "Remote Ollama/OpenAI API URL"
3. Put your openai or ollama server, such as http://ollama-host:11434 or http://lm-studio-machine:1234/
4. save & test
5. If it works, then you can run `sudo docker stop nomad_ollama` to stop the existing ollama install.


### Switching back to the nomad managed ollama
1. Go to AI Assistant in the settings page (ie nomad-server/settings/models) 
2. find "Remote Ollama/OpenAI API URL"
3. click clear
4. go to apps under settings
5. click Start or Install next to AI Assistant
