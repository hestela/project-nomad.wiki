As of v1.31.0, you can use either your own ollama or other local AI providers such as LM Studio.  
**NOTE**: if using this feature, model downloads are only supported if you are using ollama.   
You can also use this feature to run ollama/lm-studio on the same host as your nomad server.  
If you try to use llama.cpp

If you have not used the AI Assistant yet:
1. Go to the easy setup
2. Checkbox ai assistant
3. Checkbox remote ollama
4. Put your openai or ollama server, such as http://ollama-host:11434 or http://lm-studio-machine:1234/
5. click through the rest of easy install and now you should be able to open the ai assistant.

If you have used the AI Assistant before:
1. Go to AI Assistant in the settings page (ie nomad-server/settings/models) 
2. find "Remote Ollama/OpenAI API URL"
3. Put your openai or ollama server, such as http://ollama-host:11434 or http://lm-studio-machine:1234/
4. save & test
5. If it works, then you can run `sudo docker stop nomad_ollama` to stop the existing ollama install.




