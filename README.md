# Kolekt

**Collect. Track. Stay Transparent.**

Kolekt is a digital collection and contribution platform designed to make it easier for people to contribute to a shared cause and keep track of collection activity. A collection can be shared through a public link, allowing contributors to view its details, see the progress made so far, provide their information, and make a contribution without creating an account or installing an application.

This repository contains the project developed during the sprint.

> **Live example:** [View the Kolekt public collection](https://kolekt.pxxl.pro/c/hii-82rzk)

---

## Table of Contents

- [Project Overview](#project-overview)
- [The Problem](#the-problem)
- [Project Goals](#project-goals)
- [How Kolekt Works](#how-kolekt-works)
- [Features](#features)
- [Technology and Project Setup](#technology-and-project-setup)
- [Running the Project Locally](#running-the-project-locally)
- [AI Tools Used During the Sprint](#ai-tools-used-during-the-sprint)
- [Development Notes](#development-notes)
- [Future Improvements](#future-improvements)
- [Project Summary](#project-summary)

---

## Project Overview

Kolekt provides a simple public-facing experience for collecting contributions. Each collection has a dedicated page containing information supplied by its organiser, the contribution amount, the collection's current progress, and relevant payment information.

The public collection page is intended to give contributors the information they need before paying. It shows how much has been collected, how many contributions have been recorded, and a list of recent verified contributors. Contributors can also provide their details and make a payment directly from the page.

Kolekt also provides a way for someone who has already paid to check their payment information, including what has been received, their balance, and their receipts.

The aim is to make the contribution process straightforward while improving visibility into collection activity.

## The Problem

Collecting money from multiple people can become difficult to coordinate. Organisers and contributors may have to rely on scattered messages, manual records, and individual payment confirmations. This can make it harder to understand the progress of a collection or confirm whether a contribution has been recorded.

Contributors may also be uncertain about the status of a collection or what has been received after making a payment.

Kolekt addresses this problem through a shareable collection page that brings key collection information and contribution actions together in one place.

## Project Goals

The project focuses on the following goals:

1. **Make contributions accessible:** Let people open a collection through a shared link without needing to install an app or create an account.
2. **Make collection progress visible:** Display the amount collected and the number of contributions recorded.
3. **Improve transparency:** Show recent verified contributors and provide a way for contributors to check payment-related information.
4. **Keep the process simple:** Present the collection details, contribution amount, contributor information fields, and payment action in a clear flow.
5. **Give contributors useful records:** Make it possible for contributors to check what has been received, their balance, and their receipts.

## How Kolekt Works

The public collection experience follows a straightforward process:

1. **Open a collection link.** The organiser shares a public URL with potential contributors.
2. **Review the collection.** The contributor can see the collection title, organiser information, description, status, contribution amount, and deadline information where available.
3. **Check the progress.** The page displays the amount collected so far, the number of contributions, and recent verified contributors.
4. **Enter contributor information.** The contributor provides the details requested by the organiser.
5. **Make a contribution.** The contributor uses the payment action shown on the collection page.
6. **Check a previous payment.** Someone who has already paid can use the payment-checking option to view what has been received, their balance, and available receipts.

The public page indicates that contributors do not need an account or a separate application to make a contribution.

## Features

The following features are visible in the public Kolekt collection experience.

### 1. Public Collection Page

Each collection is presented on a dedicated public page that can be shared through a link.

The page displays:
- Collection title.
- Collection status.
- Organiser name and information.
- Description or purpose of the collection.
- Contribution amount.
- Deadline information, where applicable.

This gives contributors context about the collection before they decide to contribute.

### 2. Collection Progress

The page provides a progress snapshot so visitors can understand the activity on a collection.

It includes:
- **Amount collected:** The total amount recorded as collected so far.
- **Contribution count:** The number of contributions recorded.
- **Recent contributors:** A list of recent contributors marked as verified.

These details help make collection activity more visible to people viewing the public page.

### 3. Contributor Information Form

The contribution flow asks the contributor to provide the information requested by the organiser. The public example includes a required full-name field.

Collecting contributor information helps associate a contribution with the person making it.

### 4. Direct Contribution Action

A payment action is displayed alongside the contribution amount. This allows a contributor to proceed from reviewing the collection to making a payment.

The public page also communicates that an account or separate app is not required to contribute.

### 5. Payment Checking

For people who have already paid, the page provides a **“Check my payment”** option.

The accompanying description indicates that contributors can use this option to check:
- What has been received.
- Their balance.
- Their receipts.

This gives contributors a way to revisit payment-related information after making a contribution.

### 6. Verified Contributor Activity

A recent-contributors section displays contributors whose contributions are marked as verified.

Showing verified activity gives visitors additional visibility into contributions recorded for the collection.

### 7. Collection Deadline Information

The page displays deadline information. Where a collection has no deadline, this is communicated to visitors rather than leaving the information unclear.

---

## Technology and Project Setup

The exact framework, package manager, dependencies, and environment variables should be documented from the source code in this repository.

Before running the project, check the project files for:
- The framework and runtime used.
- The package manager and lockfile.
- Available scripts in `package.json`, if the project uses Node.js.
- Required environment variables and any example environment file.
- Database, payment, or other external service configuration, if applicable.

Do not add real credentials, private keys, payment secrets, or other sensitive values to the repository.

## Running the Project Locally

Follow the instructions that match the actual project structure.

### Prerequisites

Install the runtime and package manager required by the project. For a Node.js project, this will normally include:
- Node.js.
- npm, or the package manager indicated by the repository's lockfile.
- Git.
- A code editor such as Visual Studio Code.

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Move into the project directory:

   ```bash
   cd <project-folder>
   ```

3. Install dependencies using the package manager configured for the project. For an npm project:

   ```bash
   npm install
   ```

4. Configure the environment variables required by the application. If the repository contains an example environment file, use it as a guide and create the local environment file expected by the project.

5. Start the development server using the script defined by the project. For an npm project that provides a `dev` script:

   ```bash
   npm run dev
   ```

6. Open the local address printed in the terminal.

> **Setup note:** The commands above are a general guide for an npm-based application, not a verified description of this repository's scripts. Confirm the actual scripts in `package.json` and the required configuration files before relying on them. If the project uses another framework or package manager, update this section accordingly.

---

## AI Tools Used During the Sprint

AI tools were used as supporting resources during the sprint. They assisted with investigation, troubleshooting, reviewing technical approaches, and preparing project documentation.

### ChatGPT

Used as an AI assistant to:
- Help investigate technical questions encountered during development.
- Explain errors and unfamiliar technical concepts.
- Suggest possible debugging steps and approaches to resolving issues.
- Assist with organising and refining project documentation.

### Claude

Used as an additional AI assistant to:
- Help analyse technical problems.
- Review implementation questions and possible solutions.
- Explain concepts and help reason through development challenges.
- Provide another perspective when evaluating an issue or approach.

### GitHub Copilot

Used as a development support tool to:
- Assist with understanding code and existing implementation.
- Provide contextual suggestions while troubleshooting.
- Help investigate errors and possible fixes.
- Support the development workflow inside the code editor.

**AI-use note:** These tools supported the development process; they do not replace testing, verification, or the team's responsibility for the final implementation. The project team reviewed and applied suggestions as appropriate.

---

## Development Notes

- The live example linked above is a public collection page and demonstrates the contributor-facing experience.
- Feature descriptions in this README are based on the functionality and information visible on that public page.
- The public page alone does not establish the repository's internal architecture, backend implementation, database design, payment provider, or exact local development commands. Those details should be added after checking the source code and project configuration.
- Do not describe a payment as successful or verified unless the application's actual payment and verification process confirms that status.

## Future Improvements

Possible areas for future development include:

- A dedicated organiser dashboard for creating and managing collections.
- More detailed collection analytics and contribution history.
- Improved contributor notifications and payment-status updates.
- Additional payment methods, depending on supported payment providers.
- Exportable contribution reports for organisers.
- Clearer collection settings for deadlines, contribution amounts, and visibility.
- Expanded accessibility and mobile usability testing.

These are potential future improvements and should not be interpreted as features already completed in the sprint.

## Project Summary

Kolekt is built around a simple idea: making group collections easier to access and easier to follow.

By bringing collection details, progress information, contributor activity, and payment-checking options together on a shareable page, Kolekt aims to make contributing more convenient and collection activity more transparent.

**Kolekt — Collect. Track. Stay Transparent.**
