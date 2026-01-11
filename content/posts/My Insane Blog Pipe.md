---
title: My Insane Blog Pipeline
date: 2026-01-08
draft: false
tags:
  - blog
---

# Obsidian

- Obsidian is the BEST notes application in the world

## The Setup

- Create a new folder labeled posts. This is where you will add your blog posts. 
- ...that's all you have to do
- To find where your Obsidian directories are, right click your posts folder and choose show in system explorer
	- Mine is in C:\Users\david\david-obsidian-vault\posts
- You'll need this directory in upcoming steps.

# Hugo

- Will take your mark down files (.md) and turn them into website code

## The Setup

- Install Git: https://github.com/git-guides/install-git
	- Verify with ==git version== in Powershell
- Install Go: https://go.dev/dl/
	-  Verify with ==go version== in Powershell
- Install Hugo: https://gohugo.io/installation/
	- Download prebuild binaries (windows amd64)
	- Extract the archive and copy the .exe in the folder of your choice
		- Mine is C:\Program Files\Hugo
	- In order for us to use that command, we have to add that to our system environment variables (our path)
		- Windows > Edit the system environment variables > Environment variables > Path > Edit > New > C:\Program Files\Hugo
		- Verify with ==hugo version== in Powershell
	- Navigate to a directory where you want to store your website
		- Mine is C:\Users\david\Documents
		- On Powershell: ==cd .\Documents==
		- Then ==hugo new site davidblog==
		- Then ==cd .\davidblog==
		- Then ==git init==
		- Then ==git config --global user.name "David7502"==
		- Then ==git config --global user.email "davidguillo87@gmail.com"==
- Download a Hugo Theme: https://themes.gohugo.io
	- Choose the terminal theme
	- Follow the instructions to install it as a git submodule
		- ==git submodule add -f https://github.com/panr/hugo-theme-terminal.git themes/terminal==
	- Make sure your Hugo configuration file matches the theme
		- Take the How to configure (stop before [modules])
		- ==notepad hugo.toml==
		- Replace everything with what you've just copied and save it
- Test your site
	- ==hugo server -t terminal==
	- Test it and if it works stop it
- Create the folder that will host your blog
	- ==cd .\content==
	- ==mkdir posts==
- Now we need the posts folder in Obsidian to sync with that posts folder
	- ==robocopy "C:\Users\david\david-obsidian-vault\posts" "C:\Users\david\Documents\davidblog\content\posts" /mir==
	- ==cd ..==
	- ==hugo server -t terminal==

We should now see the content of Obsidian in our blog. We can add a title and a date in Obsidian by working with . We need to go in source mode in Obsidian (3 dots in the top right corner) and add this:

Then deactivate the source mode. 
Run the robocopy command again and the website will update