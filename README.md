# Initialize git in the folder
git init

# Add all files to the repository
git add .

# Create your first commit
git commit -m "Initial commit of Ryta Study Assistant"

# Link your local folder to your GitHub repository
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push the code to GitHub
git push -u origin main
