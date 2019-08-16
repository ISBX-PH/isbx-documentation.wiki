# 1. For Eclipse & Jenkins Users
You need to set the PATH into: <br>
`export PATH=/usr/local/bin:/usr/bin:$PATH`

# 2. Install Homebrew
Install Homebrew by pasting script below on your terminal <br>
`$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

# 3. Install Java
3.1. Install Java by pasting the script below on your terminal (This will install the latest Oracle JDK.) <br>
`brew cask install java8`

3.2. Check what version was installed. Use the script below. <br>
`brew cask info java`

# 4. Install Maven
Install Maven by pasting the script below on your terminal. <br>
`brew install maven`

# 5. Create and Configure BitBucket Account
* Register
    * Wait for your invitation
    * Set up your two-step verification

* Create and Integrate SSH Key
    * Log in your BitBucket account
    * Go to "Settings" then go to "SSH Keys"
    * Open your terminal
    * Enter the following: <br>
`ssh-keygen -t rsa -C "*your.email@example.com*" -b 4096` <br>
_Note: Don't forget to change your.email@example.com_
    * You will be prompted to enter a file path to save your SSH key, you can hit "Enter" to use the suggested path
    * You will be prompted to enter a password, you can hit "Enter" to skip
    * Enter the following: <br>
`cat ~/.ssh/id_rsa.pub`
    * Copy your public SSH then paste it on your BitBucket
    * Click on Add Key

# 6. Install Appium
* Download the Appium dmg file
* Open the dmg file
* Move Appium inside your application folder
---
_Note: You can check this [link](https://github.com/appium/appium-for-mac#installation) for more guidelines_