Phase 1: Set up the Tools
These commands install the "engines" needed to build the software.

Install Homebrew:
Copy and paste this entire line. It will ask for your Mac password (you won't see characters as you type, just hit Enter):
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Add Homebrew to your Path:
After it finishes, the Terminal will show 2-3 lines starting with echo 'eval.... Copy and paste those specific lines from your Terminal window back into the prompt. This activates Homebrew.

Install Git and Node.js:
Run this to install the code-downloader and the JavaScript engine:
brew install git node@22

Link Node:
Run this to make sure your Mac uses the version you just downloaded:
brew link --overwrite node@22

Phase 2: Download and Build the App
Now we actually handle the OpenFlexure code.

Go to your Desktop:
cd ~/Desktop

Clone the Repository:
This downloads the source code folder to your desktop:
git clone https://gitlab.com/openflexure/openflexure-connect.git

Enter the folder:
cd openflexure-connect

Install the App's "Ingredients" (Dependencies):
This part takes a few minutes. It downloads all the smaller parts the app needs:
npm install

Phase 3: Launch and Package
Now we actually make the app run on your M3 Pro.

Test Run (The "Developer" Launch):
This will open the app immediately to make sure it works:
npm run dev
If a window pops up with the OpenFlexure logo, you’ve succeeded!

Build the permanent Mac App:
Close the app, go back to Terminal, and run:
npm run build:mac

Where is your App now?
Once step 10 is done:

Open your Desktop in Finder.

Open the openflexure-connect folder.

Open the folder named dist.

Inside, you will find a file named OpenFlexure Connect.app (it might be inside a sub-folder called mac-arm64).

Drag that into your Applications folder like any other app!

Troubleshooting the M3 Pro
If you get an error during npm install that mentions "Python" or "Xcode," run this command once and try step 8 again:
xcode-select --install

Did the "npm install" (Step 8) finish without a red "Error" message?
