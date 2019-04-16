# Check for any existing key, if there is name as id_rsa or id_rsa.pub
`ls -al ~/.ssh`
# If not, create a new pair by 
`ssh-keygen -o`. 
 Leave all empty, or name them accordingly.
# Adding SSH-key to SSH-Agent 
`eval "$(ssh-agent -s)"` 

`ssh-add ~/.ssh/id_rsa`
# Add SSH key to Github account 
Copy .pub file data. Other Option to copy clipboard in Linux Based System

`sudo apt-get install xclip`
 
`xclip -sel clip < ~/.ssh/id_rsa.pub`

# Go To Settings(Github/Bitbucket) (Rightmost button near profile(github)) => SSH and GPG Keys => Add New SSH .
### Add Suitable Title and copy .pub file data(begins with ssh-sah, ssh-rsa, etc) to KEY. Add SSH Key.

And Done!!
