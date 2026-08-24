# Reasoning resp. Motivation
Thanks to the openness of other developers—and because GitHub is free for me as an individual—I’m able to create my own Dockerfiles and images. These combine the functions of a wide variety of software packages into a runnable environment known as a container. I have the necessary resources on my PC. Step by step—often through trial and error, and of course by learning from others—I arrive at a solution to my chosen problem, or rather, puzzle. Yes, for me, it’s all a wonderful puzzle environment, and when I succeed, it’s a lot of fun. 

Now that I’ve successfully created an image based on Alpine Linux and one based on Debian Linux, I’d like to be able to figure out which software packages are included in each. After I managed to do this on my PC, my favorite AI chatbot (Mistral Vibe) suggested that I automate this process. That struck me as an interesting puzzle to tackle. This way, I’m getting to know YTML in the GitHub environment, and at the same time, it’s a manageable problem. The AI chatbot is helpful when I’m looking for possible solutions, but it’s by no means always right, which keeps it fun for me. There’s still plenty left for me to figure out on my own.

First, I summarized the sequence of commands I want to use to retrieve the information I need from the containers in the script [`show-container-releases.sh`](https://github.com/Widukind42/Docker_ytdlp_alpine/blob/main/.github/scripts/show-container-releases.sh).
The Bash script I use to create or update the [`PackageInventory.md`](https://github.com/Widukind42/Docker_ytdlp_alpine/blob/main/PackageInventory.md) file is [`update-inventory.yml`](https://github.com/Widukind42/Docker_ytdlp_alpine/blob/main/.github/workflows/update-inventory.yml).
Figuring out the correct paths within the container environment was a matter of trial and error. Unfortunately, I didn't use the log files propperly or were to impatient. Most of the time, I could only saw that a run had aborted and the corresponding error code. At least I was able to determine at which step the abort occurred. Since the first step abort not, I was already certain that I could use Podman as the container environment. The rest speaks for itself.

Today I see the output in the log file that I missed yesterday. I'm going to try to figure out how much patience I'll need to muster until the log files are ready for me.
 *** Translated with www.DeepL.com/Translator (free version) ***


