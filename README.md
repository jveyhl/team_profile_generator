# Team Profile Generator

A command-line application that takes in information about the employees on a software engineering team and generates an HTML webpage with a card summarizing each person. It is built with object-oriented JavaScript and tested with Jest.

This is the Object-Oriented Programming Challenge from a coding boot camp. The app runs locally, so a walkthrough video demonstrates it.

## Walkthrough Video

[Watch the walkthrough video](https://drive.google.com/file/d/1__d4FdLd2jmNIso6NGMJeyJ2nD5WJXpd/view?usp=sharing)

## Screenshot

![The generated Meet The Team page, with cards for Sara the Manager, Phil the Engineer and Steve the Intern](images/screenshot.png)

## Features

- **Guided prompts:** the app asks for a team Manager first, then lets you add as many Engineers and Interns as you like, and finish when you are done.
- **Input validation:** none of the required fields can be left empty.
- **A card for each person** showing their name, role, ID and email, plus their office number (Manager), GitHub username (Engineer) or school (Intern).
- **Clickable details:** emails open a mail message, office numbers open a phone link, and GitHub usernames link to the person's GitHub profile.
- **Unit tests:** 17 Jest tests across 4 test suites cover the classes.

## Built With

- [Node.js](https://nodejs.org/)
- [Inquirer](https://github.com/SBoudrias/Inquirer.js) (v8) for the prompts
- [Jest](https://jestjs.io/) for testing
- [Bootstrap 5](https://getbootstrap.com/) for the styling of the generated page

## Getting Started

You need [Node.js](https://nodejs.org/) installed.

```bash
git clone https://github.com/jveyhl/team_profile_generator.git
cd team_profile_generator
npm install
node index.js
```

Answer the prompts. When you choose "I'm finished building my team!", the app writes the page to **`dist/index.html`**. Open that file in your browser to see your team. Each time you run the app, it replaces that file, and the version in the repository is only sample output.

### Running the tests

```bash
npm test
```

## How It Is Organized

The app uses a parent class, `Employee`, and three child classes that extend it:

```mermaid
classDiagram
    Employee <|-- Manager
    Employee <|-- Engineer
    Employee <|-- Intern

    class Employee {
        name
        id
        email
        getName()
        getId()
        getEmail()
        getRole()
    }
    class Manager {
        officeNumber
        getOfficeNumber()
        getRole()
    }
    class Engineer {
        github
        getGitHub()
        getRole()
    }
    class Intern {
        school
        getSchool()
        getRole()
    }
```

Each child class adds its own detail and overrides `getRole()` to return its job title.

## Project Structure

```
team_profile_generator/
├── __tests__/          Jest tests for each class
├── dist/
│   └── index.html      The generated team page
├── lib/                The Employee, Manager, Engineer and Intern classes
├── src/
│   ├── style.css
│   └── template.js     Builds the HTML for the team page
├── images/             Screenshot used in this README
└── index.js            The prompts, which gather the team and write the page
```

## Credits

Built as the Object-Oriented Programming Challenge in a coding boot camp.
