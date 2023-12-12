# Welcome to the elixir-no-webpages wiki!

## Here are some useful links to documentations of the various tools in our tech stack

1. [AstroJS](https://docs.astro.build/en/getting-started/) - Our Static site generator (SSG)
2. [TailwindCSS](https://tailwindcss.com/) - Our styling system
3. [ReactJS](https://react.dev/reference/react) - When we need complex JS interactivity
4. [TypeScript](https://www.typescriptlang.org/docs/) - Not the prettiest website or the most easy to navigate, but does the job.

## GitHub Tutorial for Beginners

#### 1. **Create a GitHub Account:**
   - Go to [GitHub](https://github.com/).
   - Click on "Sign up" and fill in the required information (username, email, password).
   - Follow the instructions to verify your email.

![Git01](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/9df62f2b-3486-482d-b18b-ccf81f196118)

#### 2. **Access Repository and Request Permission:**
   - If someone else owns the repository, ask them to add you as a collaborator(in our case, please contact [Joshua Baskaran](joshua.baskaran@uit.no)).

#### 3. For regular users:

#### 3.1. After gaining access to the repository, you will be able to navigate through the project folders.

![image](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/60746edc-c965-4667-a3c8-b28ad2da8c51)

#### 3.2. You can edit any present file, but for organizational purposes, it is recommended that you first create a branch to preview your changes before merging them into the main project. To create a branch, you need to click on the 'branches' section.

![Git02](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/e79ef513-d076-4d7f-a90b-ef62a6305138)

#### 3.3. Click on 'New branch.' Select the name of the new branch, something like 'Test_tutorial,' and choose the repository it will be based on.

![Git03](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/834e2e55-ba54-4cfc-8e69-52b63c99a12b)

---

![image](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/018a6ebd-faef-40fa-a531-54de3a37451c)

#### 3.4. Once the new branch is created, navigate to the folder or file you want to modify. Click the edit button, make the necessary changes, and then click 'commit changes.'

![Git04](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/216b0448-947f-456f-9a85-b746b9ebfaff)

---

![Git05](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/1ce594a5-31be-4ee0-81d6-9abbf2a6bcd1)

#### 3.5. Write a title for your modification, such as 'Update tromsoe.astro' add any additional comments if desired, and click 'commit changes' again.

![Git06](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/13e85350-bf7d-49a9-8b13-8b4239320914)

#### 3.6. If you wish to create a new file, navigate to a project folder. Click on 'Add new file' or 'Upload files.'

![Git07](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/be605da2-4c1d-490f-9677-4a088da4eaad)

#### 3.7. Specify the file name (1) and add the content(2). And just like in the editing process, when you finish the content, click 'Commit changes'(3) and choose a title for your modification."

![Git08](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/de01e631-4006-4181-8832-1e2218af3d5e)

---

![Git09](https://github.com/ELIXIR-NO/elixir-no-webpages/assets/21042219/61feee5d-32a4-419e-ac8f-d26cc8618627)

#### 4. For users familiar with terminal commands:

#### 4.1. **Install Git:**
   - Download and install Git from [Git Official Website](https://git-scm.com/downloads).

#### 4.2. **Configure Git:**
   - Open a terminal or command prompt.
   - Set your username and email:
     ```bash
     git config --global user.name "Your Username"
     git config --global user.email "your.email@example.com"
     ```

#### 4.3. **Clone the Repository:**
   - Go to the repository on GitHub.
   - Click on the "Code" button and copy the repository URL.
   - Open a terminal/command prompt and run:
     ```bash
     git clone https://github.com/ELIXIR-NO/elixir-no-webpages.git
     cd elixir-no-webpages
     ```

#### 4.4. **Create a New Branch:**
   - It's good practice to work in a separate branch for each feature or bug fix.
   - Create a new branch:
     ```bash
     git checkout -b new-branch
     ```

#### 4.5. **Make Changes:**
   - Open the project in your favorite code editor.
   - Make the desired changes. For more detailed instructions, refer to [Making Changes/Add Content]().

#### 4.6. **Commit Changes:**
   - After making changes, stage them and commit:
     ```bash
     git add .
     git commit -m "Description of the changes"
     ```

#### 4.7. **Push Changes to GitHub:**
   - Push your changes to the repository:
     ```bash
     git push origin new-branch
     ```

#### 4.8. **Create a Pull Request:**
   - Go to the repository on GitHub.
   - Switch to the branch you just pushed.
   - Click on "New pull request."
   - Write a title and description for your changes.
   - Submit the pull request.

#### 4.9. **Merge Changes:**
   - If you own the repository, you can merge the changes.
   - Review the changes and click "Merge pull request."

