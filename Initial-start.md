# How start the project
### Run followed commands
```bash
git clone https://github.com/MaximSaveliev/freelancer_md.git
cd freelancer_md
code . # to run in VSCode
```

### Before start implement any task
Create pull changes from master create new branch and work in new branch
```bash
git checkout master
git pull
git checkout -b new_name_of_the_branch

# after changes
git add . # to add all changes
git add name_of_files__folders # add specific files
git commit -m 'Descriptive message'
git push -u origin name_of_the_branch_where_you_worked
```
**Create PR and sent link to colleagues for review** \
**If approved and no conflicts with master merge**

### Run Frontend
```bash
cd freelancer_md
cd frontend
npm install # run once to download all necessary dependencies, or after new added libs
npm run dev # run front on http://localhost:3000/ 
```