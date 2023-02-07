## **Ops 201 Class 02 - Reading**
### **[Dev Tools]**

(https://docs.github.com/en/get-started)
(https://code.visualstudio.com/docs)

## **Why topics matters as it relates to module**
- Github and VS Code will be used all throughout the Code Fellows curriculum and is prevalent throughout the tech industry, so it is essential we create a firm foundation

## **Reading Notes**

### **Github**
- **Github** - web based platform used for collaborarion that includes version control
    - Essential in the coding workplace and therefore a valuable asset for cybersecurity professionals
- **Creating a repository**
    - Projects are typically divided into separate **repositories**
        - Can contain almost any type of data (files, folders, images, videos, etc.)
        - Can contain an optional **README file** - relevant info about repository written in Markdown language
    - Select **+** in upper right hand corner of Github home page, select **New Repository** from drop down menu
        - Enter repository name, provide description, select **Add a README file**
        - Select **Public** or **Private**, click **Create repository**
- **Creating a Branch**
    - **Branch** - used to create multiple versions of one repository, default branch is **main** or **master**
        - Typically used to make modifications without changing the original source code
        - Any modifications made will only be implemented once you merge your modified branch into **main** branch
    - Click **Code** tab of repository home screen, click **main** drop down at top of file list
        - Input **branch name**, click **Create branch: readme-edits from main**
- **Making and committing changes**
    - **Commit** - saved modification to files in your repository
        - Commit must include **commit message (-m)** describing commit
    - On your new branch home screen click **README.md** file
        - Click **pencil icon** to edit, edit doc, in **Commit changes** box describe changes, click **Commit changes**
        - Changes are only implemented on README.md file of your new branch, contains different content then main
- **Opening a pull request**
    - **Pull** - pull request proposes modifications for review, if accepted modifications are merged into main branch
        - Emphasizes differences (color coded) between new branch and main branch for approving authority
        - **@mention** - feature that allows you to request feedback from individual or team
    - Click **Pull Requests** tab in repository home screen, click **New pull request**
        - Select your **new branch** to compare with original **main** branch
        - If all changes authorized click **Create Pull Request**
- **Merging your pull request**
    - **Merge** - incorporates modifications made to branch into **main** branch
        - If any conflicts exist merging will be denied and alert message will be provided
    - Click **Merge pull request** to merge modifications into main, click **Confirm merge**
        - Click **Delete branch**, create new branch off **main** branch for any new modifications

### **Visual Studio Code**
- **Visual Studio Code** - cross platform code editor that provides monthly updates (features & bugs)
    - Supports auto-updating, can manually update running **Help > Check for Updates** (Linux/Windows) or **Code > Check for Updates** on macOS
    - Provides nightly builds if desired as well as a portable mode
- **VS Code extentions support:**
    - **Languages** - C++, C#, Go, Java, Python
    - **Tools** - ESLint, JSHint , PowerShell
    - **Debuggers** - PHP XDebug
    - **Keymaps** - Vim, Sublime Text, IntelliJ, Emacs, Atom, Brackets, Visual Studio, Eclipse
- **Determine VS Code version**
    - Linux & Windows - Select **Help > About**
    - macOS - Select **Code > About Visual Studio Code**
- **Clean uninstall of VS Code**
    - **Windows** - Delete **%APPDATA%\Code** and **%USERPROFILE%\.vscode**
    - **macOS** - Delete **$HOME/Library/Application Support/Code** and **~/.vscode**
    - **Linux** - Delete **$HOME/.config/Code** and **~/.vscode**

## **Things I want to know more about**
- What other applications are Git & Github compatible with? Which are most popular and why?
- What are the primary uses for Github in the cybersecurity industry?
- What are the top IDE's currently used by programmers and where does VS Code sit?
