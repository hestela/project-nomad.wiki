# Non-Nvidia GPUs
Project Nomad's managed ollama installation only supports Nvidia GPUs.  
However, using the remote ollama feature, you can bring your own Ollama, LM-Studio or similar OpenAI compatible provider to use other GPUs.  
Ollama has support for: 
- AMD through ROCm or Vulkan
- Intel ARC through Vulkan
- Apple via Metal
See [Hardware Support - Ollama](https://docs.ollama.com/gpu) for how to setup.

# Older CPUs
Some older CPUs will have issues running some of the software dependencies that nomad uses.  
Example error messages:
```
Fatal glibc error: CPU does not support x86-64-v2
```
```
Illegal instruction (core dumped)
```
At the moment, the main source of issues is mysql which requires a CPU with x86-64-v2 support.  
[See Wikipedia](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels) for some examples of CPUs with v2 support.
It is recommended that you either get a slightly newer CPU with v2 support or try other projects such as [Internet in a Box](https://internet-in-a-box.org/).  
You can try the below workaround but there is no guarantee that this issue won't show up in other pieces of software that nomad uses.
```
sudo sed -i 's/image: mysql:8.0/image: mysql:8.0.0/g' /opt/project-nomad/compose.yml
yes y | sudo /opt/project-nomad/update_nomad.sh
```