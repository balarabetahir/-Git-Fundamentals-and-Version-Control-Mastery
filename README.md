<img width="2752" height="1536" alt="Version_Control_Workflow_Guide" src="https://github.com/user-attachments/assets/ff61ba2a-9c62-4913-b939-2195e131b374" />

# -Git-Fundamentals-and-Version-Control-Mastery

Master Git basics through hands-on projects. Learn branching merging and conflict resolution. Push code to GitHub with confidence today.

<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Learn Git Fundamentals

**Project Link:** [View Project](https://nextwork.ai/projects/8bf3bcb5-a70d-418a-9c76-251365f69028)

## Project Overview: Learning Git Version Control

### Goals and objectives

In this project, I'm building a Git repository that tracks a markdown learning log. I will create a file, make edits across multiple commits, and practice branching. I am doing this so that I can master version control fundamentals. I need to learn how to resolve merge conflicts and push my work to GitHub. This hands on experience will protect my future projects from accidental data loss. I will also create a public GitHub repository to showcase my commit history. My secret mission is to add a profile README to my GitHub page. This project requires no prior knowledge, and I will follow the setup instructions carefully. I am excited to complete this in about 45 minutes.

## Setting Up the Development Environment

### Installing Git and Cursor

In this step, I'm setting up my GitHub account and connecting it to my local machine. I will create a personal access token or configure SSH keys for secure authentication. I am doing this so that I can push my local commits to a remote repository without constant password prompts. I will also verify my Git configuration with my name and email. This ensures my commits are properly attributed on GitHub. I am making sure my editor terminal is ready to run Git commands smoothly. I will test the connection by cloning a test repository. This preparation saves me time later and avoids authentication errors. I feel confident my setup is complete and secure.

![Image](https://nextwork.ai/radiant_blue_innocent_pawpaw/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_ryyzlsf8)

## Configuring Git and Creating the Learning Log

### Setting up Git identity and project file

In this step, I'm setting up my Git identity and project folder. I will configure my user name and email globally so every commit is properly attributed. I am creating a new directory for my learning log and opening it in my code editor. Then I will write my first Markdown file with some initial content. I am doing this so that I can start tracking changes with a clear author history and a structured workspace. This foundation makes my commits meaningful and my project organized. I am ready to initialize my repository after this step. My identity is now linked to every change I make.

![Image](https://nextwork.ai/radiant_blue_innocent_pawpaw/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_d6lm2bxt)

### Understanding global Git configuration

The --global flag means my Git identity applies to every repository on my computer, not just this one project. I used a specific email because it needs to match my GitHub account so my commits link to my profile properly. This makes my contributions visible and attributed to me online. Without the global flag, I would have to set my name and email for each new project separately. Using the correct email ensures my commit history on GitHub shows my avatar and account. This step is crucial for collaboration and tracking my work over time. I feel confident my identity is set correctly now.

## Initializing a Repository and Making Commits

### Creating the first commits

In this step, I'm setting up my Git repository by initializing it in my project folder. I will add my learning-log.md file to the staging area and make my first commit. Then I will edit the file to add more content and make a second commit. I am doing this so that I can capture real snapshots of my file evolving over time and practice the commit workflow. I will also verify my history using git log to see my commits. This builds my confidence in tracking changes and understanding the commit lifecycle. I am ready to start saving my work with Git.

![Image](https://nextwork.ai/radiant_blue_innocent_pawpaw/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_blkivqea)

### Understanding git add vs git commit

git add does the staging of my specific file changes, preparing them for the next snapshot. It lets me select exactly what I want to save. git commit does the permanent saving of those staged changes, creating a snapshot with a unique ID and a descriptive message. The commit records the change with my name and a timestamp. I can add multiple files before a single commit. This separation gives me control and review time before finalizing my history. I use add to build my next snapshot and commit to seal it. Without add, commit would have nothing to save. This two step process keeps my project history clean and intentional.

## Branching and Working in Parallel

### Creating and switching branches

In this step, I'm creating a new branch to work on a separate version of my learning log. I will switch to that branch and make a commit that changes the file in one way. Then I will switch back to main and make a different conflicting change to the same part of the file. I am doing this so that I can practice resolving a merge conflict when I try to combine these two branches later. This simulates a real team scenario where multiple people edit the same line. I want to learn how Git handles these situations and how I can fix them manually. This skill is essential for collaborating safely. I am ready to create my branch and set up the conflict.

![Image](https://nextwork.ai/radiant_blue_innocent_pawpaw/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_drz4zcda)

### Why merge conflicts occur

A merge conflict happens because Git cannot automatically decide which version of the same lines to keep when I try to combine two branches. Both branches have changed the exact same section in different ways. Git sees two different histories and does not know my intention. It asks me to manually choose the correct version or combine them. This is a normal part of collaboration and not an error. I need to resolve it by editing the file and selecting the final content. After that, I stage and commit the resolved version. This teaches me how to handle competing changes safely. I am prepared to fix this conflict in the next step.

## Merging Branches and Resolving Conflicts

### Merging feature branches into main

In this step, I'm merging the add-resources branch into my main branch. I will intentionally trigger a merge conflict because both branches changed the same section of my file. I am doing this so that I can practice reading Git's conflict markers and manually resolving the differences. I will edit the file to keep the best parts from both versions, stage the resolved content, and complete the merge commit. This experience teaches me how to handle real collaboration issues. I am learning to fix conflicts calmly and correctly. This skill protects my project from broken merges. I am ready to face the conflict and resolve it.

![Image](https://nextwork.ai/radiant_blue_innocent_pawpaw/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_0e34g9cu)

### Interpreting Git conflict markers

The conflict markers show me exactly where Git cannot decide which version to keep. The HEAD section contains the changes from my current branch, which is main. The other section contains the changes from the branch I am trying to merge, which is add-resources. The equals sign separates these two conflicting versions. I need to delete all the marker lines and choose the final content I want. This might be one side, the other, or a combination of both. Git gives me full control to resolve the conflict manually. I am learning to read these markers and make informed decisions. This skill is vital for team collaboration. I feel more confident now.

## Publishing to GitHub

### Creating a remote repository

In this step, I'm setting up a public repository on GitHub and connecting it to my local project. I will create a new repository on the GitHub website and then push my entire commit history, including all branches and the merge, to that remote location. I am doing this so that I can back up my work online and share it with others. This also makes my full commit graph visible to anyone with the link. I am verifying that my branches and merge appear correctly on GitHub. This step solidifies my understanding of the complete Git workflow. I am ready to publish my learning log for the world to see. This is the final step in my project.

![Image](https://nextwork.ai/radiant_blue_innocent_pawpaw/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_l5jsusg6)

### Pushing local commits to GitHub

I ran git push to upload my local commits and branches to GitHub. It sends my entire history, including the merge, to the remote server. I needed a remote because Git stores my work locally by default. A remote provides a centralized backup and sharing point. Without it, my commits would stay only on my computer. The remote also enables collaboration with other developers. I connected my local repo to GitHub using git remote add origin. This creates a link between my local folder and the online repository. The push command transfers my branches and commits to that linked remote. It makes my work accessible from anywhere.

## Bonus: Building a GitHub Profile README

![Image](https://nextwork.ai/radiant_blue_innocent_pawpaw/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_5y2qcn3e)

### Commands used to publish the Profile README

In this project extension, I used the commands git add README.md, git commit -m "Add profile README", and git push to push my README to my special GitHub repository. The repository name matches my username exactly so GitHub displays it on my profile page. I staged the file, saved it as a commit, and uploaded it to the remote. This is the same workflow I practiced with my learning log. I verified my profile page to see the live result. This extension proves my Git skills are transferable to any repository. I am proud to have a personalized GitHub profile.

## Reflections and Key Takeaways

### Tools and concepts mastered

The key tools I used include Git for version control, Cursor as my code editor with its integrated terminal, and GitHub for hosting my remote repositories. I also used the command line for running Git commands like init, add, commit, branch, checkout, merge, and push. Key concepts I learnt include staging changes with add, creating snapshots with commit, branching for isolated development, and resolving merge conflicts manually. I also learned how to connect a local repo to a remote and push my history online. I now understand how commits form a timeline and how branches enable safe experimentation. I can confidently track my work and collaborate using Git.

### Time and challenges

This project took me approximately 45 minutes to complete. The most challenging part was resolving the merge conflict because I had to carefully read the markers and decide which lines to keep. I also had to remember to delete all the conflict symbols like the equals signs and angle brackets. The push to GitHub was smooth after I authenticated through my browser. I feel proud that I completed every step without major errors. This experience built my confidence in using Git for real projects. I now understand the entire workflow from init to push. I am ready to apply these skills to my own work.

### Looking ahead

I did this project today to learn how to use Git for version control, manage branches, resolve merge conflicts, and push my work to GitHub. Another skill I want to learn is collaborating with others using pull requests and code reviews. I also want to understand how to revert changes and fix mistakes in my commit history. This project gave me a strong foundation in the core Git workflow. I feel ready to apply these skills to real development projects. Thank you for guiding me through this hands on experience. I am excited to continue my learning journey. This was a great starting point for mastering version control.

---

*Built with [NextWork](https://nextwork.ai) - [View this project](https://nextwork.ai/projects/8bf3bcb5-a70d-418a-9c76-251365f69028)*

