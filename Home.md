Welcome to the Fixes--Article wiki!

## A step-by-step guide to set up and use SSH with GitHub:

# Step 1: Check for Existing SSH Keys
	First, check if you already have SSH keys on your system:

	Open a terminal or command prompt.

	Run:

	sh
	ls -al ~/.ssh
	Look for files named id_rsa and id_rsa.pub (or similar with different names like id_ed25519).

# Step 2: Generate a New SSH Key (if needed)
	If you don’t have an SSH key, generate one:

	Run the following command, replacing your_email@example.com with your email address associated GitHub:

	sh
	
	ssh-keygen -t ed25519 -C "your_email@example.com"
	If ed25519 is not supported, you can use rsa:

	sh
	
	ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
	You’ll be prompted to enter a file path to save the key. Press Enter to accept the default location.

	Enter a passphrase for added security, or leave it blank if you prefer.

# Step 3: Add Your SSH Key to the SSH Agent
	Start the SSH agent in the background:

	sh
	
	eval "$(ssh-agent -s)"
	Add your SSH private key to the SSH agent:

	sh
	
	ssh-add ~/.ssh/id_ed25519
	Or, if you used RSA:

	sh
	
	ssh-add ~/.ssh/id_rsa
# Step 4: Add Your SSH Key to GitHub
	Copy your SSH key to the clipboard:

	On macOS:

	sh
	
	pbcopy < ~/.ssh/id_ed25519.pub
	Or, for RSA:

	sh
	
	pbcopy < ~/.ssh/id_rsa.pub
	On Linux:

	sh
	
	xclip -sel clip < ~/.ssh/id_ed25519.pub
	Or, for RSA:

	sh
	
	xclip -sel clip < ~/.ssh/id_rsa.pub
	On Windows (Git Bash):

	sh
	
	cat ~/.ssh/id_ed25519.pub | clip
	Or, for RSA:

	sh
	
	cat ~/.ssh/id_rsa.pub | clip
	Add the SSH key to GitHub:

	Go to GitHub's SSH and GPG keys settings.
	Click on "New SSH key".
	Paste your key into the "Key" field.
	Add a descriptive title (e.g., "My Laptop Key").
	Click "Add SSH key".
# Step 5: Test Your SSH Connection
	Verify that your SSH key is working:

	sh
	Copy code
	ssh -T git@github.com
	You should see a message like:

	Hi username! You've successfully authenticated, but GitHub does not provide shell access.
# Step 6: Clone a Repository Using SSH
	Now you can clone repositories using SSH. Use the SSH URL for the repository:

	Go to the repository page on GitHub.

	Click the green "Code" button.

	Select "SSH" to get the SSH URL.

	For example:

sh
	
git clone git@github.com:PLP-WebTechnologies/introduction-to-css-Haymanot77.git
### Summary
Generate an SSH key if you don’t have one.
Add your SSH key to the SSH agent.
Upload your SSH key to GitHub.
Test the SSH connection.
Clone repositories using the SSH URL.
Feel free to ask if you have any questions or run into issues along the way!





