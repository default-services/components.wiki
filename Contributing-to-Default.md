## 🛠️ Making updates
1. Find an [issue](https://github.com/default-services/components/issues) you want to fix, assign it to yourself.
1. Fork the [Default Component repo](https://github.com/default-services/components), and make your changes.
1. Once your changes are done, open a new GitHub pull request.
1. Ensure your PR description clearly describes the problem, your solution, and is linked to the issue it resolves.
1. For more information on GitHub workflow basics, see: [How to Use the Github Workflow](https://youtu.be/8UguQzmswC4)
* **Don't forget to update your tickets** 


## ⚙️ Developing components 
If questions come up when following these steps, look to the other files available in these directories as examples, or email support@default.services.<br><br>
**Important notice:**<br>Currently, we cannot use [React hooks](https://reactjs.org/docs/hooks-intro.html) when creating components, as they create an `invalid hook call` warning when used with create-react-library, which is used by the Default component library. However, [we are working](https://github.com/default-services/components/issues/10) to resolve this issue.
1. Create a folder for the component in `src/components`, adding the component's `.js` and `.scss` file(s).
1. Import the component's `.scss` file in `src/assets/scss/styles.module.scss`, this is for CSS modules.
1. Create a story file for the component in `src/stories/`, similar to the other story files. 
1. From here you can run `npm run start:storybook` in terminal to easily develop your component in a controlled environment. 
1. Completed components should also include completed Storybook stories, these help display components in-action and are also used to help create examples in the Default component documentation. 
* **Don't forget to import and set `setClassName`** to allows the user to include their class names, while also keeping our CSS module class names. See other components for examples of how this works. 

## 🦟 Reporting bugs
1. **Ensure the bug was not already reported** by searching on GitHub under [Issues](https://github.com/default-services/components/issues).
1. If you're unable to find an open issue addressing the problem, [open a new one](https://github.com/default-services/components/issues/new). Be sure to include a **title and clear description**, as much relevant information as possible, and a **code sample** or an **executable test case** demonstrating the expected behavior that is not occurring.

## ❔ Questions
* Reach out to a member of the [Default team](https://github.com/orgs/default-services/people) or email support@default.services with any questions.