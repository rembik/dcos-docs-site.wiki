Assuming the legacy docs site folder is a sibling to the new one, running
`make migration` loops through all of the old project's page folder, creates
new files and folders inside of the new project in correct structure, and
transforms old front-matter to the correct format.