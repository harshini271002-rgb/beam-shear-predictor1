# beam-shear-predictor1
SHEAR BEHAVIOUR OF STAINLESS STEEL BEAMS
# 1. Initialize Git
git init

# 2. Add all your files
git add .

# 3. Create a requirements.txt file (Essential for Streamlit Cloud)
# This command lists your libraries. If it fails, just manually create the file.
pip freeze > requirements.txt
git add requirements.txt

# 4. Save your changes locally
git commit -m "Initial upload"

# 5. Connect to the link you just created
# REPLACE THE URL BELOW WITH YOUR ACTUAL GITHUB REPO LINK
git remote add origin https://github.com/YOUR_USERNAME/beam-shear-predictor.git
git branch -M main

# 6. Upload your code
git push -u origin main
