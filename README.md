# ResuMe 📝

A dynamic resume builder application built with React, developed for The Odin Project curriculum.

[View Live Demo]()

##  About

ResuMe allows users to input personal, educational, and professional details to generate a formatted resume in real-time. The core objective of this project was to master practical React patterns, specifically avoiding external libraries for state management to understand the underlying logic.

## Key Features

* Real-time Preview: The document updates instantly as the user types.

* Dynamic Sections: Users can add, edit, or delete multiple entries for Education and Experience.

* Responsive Layout: Editor and Preview pane adjust for different screen sizes.

## Tech Stack

* React.js (Hooks, Functional Components)

* Vite (Build Tool)

* CSS3 (Custom styling, Flexbox/Grid)

## Learning Outcomes

* This project focuses heavily on State Management and Event Handling:

* Lifting State Up: Managed a centralized state object in the parent component and passed data down to display components.

* Complex State Updates: Handled nested objects and arrays within the state (e.g., updating a specific field inside an array of education objects).

* Controlled Components: Built forms where React controls the input values rather than the DOM.

* Prop Drilling: Practiced passing callback functions to children to trigger state updates in the parent.

## Usage

Clone the repository:

```
git clone https://github.com/wraththevengeful/finaldraft-ss.git
```


Install dependencies:

```
npm install
```


Run the development server:

```
npm run dev
```
