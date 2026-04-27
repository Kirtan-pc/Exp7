# Angular Reactive Forms Experiment

This repository contains the practical experiment demonstrating how to create an Angular application using Reactive Forms and data binding. The project allows users to add items with a Title and Description, includes validation, and displays the added items in a dynamic list.

## How It Was Implemented

1. **Angular Setup**: The project was generated using the Angular CLI (`ng new angular-form-demo`). Since the instructions expected a traditional module-based architecture, the app was configured with `app.module.ts` rather than standalone components.
2. **Reactive Forms**: `ReactiveFormsModule` was imported into the root `AppModule` to enable the use of form groups and form controls.
3. **Form Logic**: Inside `app.component.ts`, a `FormGroup` named `itemForm` was created using `FormBuilder`. Validators were added to ensure both `title` and `description` are required before submission.
4. **Data Binding**: The `addItem()` method reads the form values and pushes them to an `items` array, which is then rendered dynamically in the HTML using the `*ngFor` structural directive.
5. **UI & Styling**: Minimal and clean CSS was applied in `app.component.css` to make the form look decent without being overly complex.

## Setup and Running Instructions

### Prerequisites
- Node.js and npm installed.
- Angular CLI installed globally (`npm install -g @angular/cli`).

### How to Run the Project
1. Clone or download this repository.
2. Navigate to the project directory:
   ```bash
   cd angular-form-demo
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   ng serve --open
   ```
5. Your default web browser will automatically open and navigate to `http://localhost:4200/`.

## Key Terminologies

- **Angular CLI**: A command-line interface tool that you use to initialize, develop, scaffold, and maintain Angular applications directly from a command shell.
- **Reactive Forms**: A model-driven approach to handling form inputs whose values change over time. It provides synchronous access to the form data model, making it easier to build robust forms.
- **FormGroup**: An Angular class that tracks the value and validity state of a group of `FormControl` instances. It aggregates the values of each child `FormControl` into one object.
- **FormBuilder**: A syntactic sugar class in Angular that makes creating instances of `FormGroup`, `FormControl`, and `FormArray` much easier and less verbose.
- **Data Binding**: The mechanism that coordinates what users see (DOM) with the application's data state. Angular provides one-way binding, two-way binding, and event binding.
- **Directives (`*ngIf`, `*ngFor`)**: Classes that add additional behavior to elements in your Angular applications. `*ngIf` conditionally includes a template based on the value of an expression. `*ngFor` instantiates a template once per item from an iterable.

## Viva Questions & Answers

**Q1: What is the main difference between Template-driven forms and Reactive forms in Angular?**
**A1:** Template-driven forms rely heavily on directives in the HTML template to create and manage the form's underlying model implicitly. They are asynchronous and good for simple scenarios. Reactive forms, on the other hand, are model-driven. You define the form's structure and validation logic explicitly in the component class using TypeScript. They are synchronous, more scalable, easier to test, and better suited for complex forms.

**Q2: How do you check if a Reactive form is valid before submitting?**
**A2:** You can check the `valid` property of the `FormGroup` instance (e.g., `this.itemForm.valid`). It returns `true` if all controls within the group have passed their validation rules. Additionally, you can disable the submit button in the template using property binding: `[disabled]="itemForm.invalid"`.

**Q3: Why do we use the `FormBuilder` service instead of directly instantiating `FormGroup` and `FormControl`?**
**A3:** While you can directly instantiate `FormGroup` and `FormControl` using the `new` keyword, it can quickly become verbose and repetitive, especially for large forms. `FormBuilder` is an injected service that provides syntactic sugar, significantly reducing the amount of boilerplate code required to build complex forms.

**Q4: What is the purpose of `ReactiveFormsModule`, and where should it be imported?**
**A4:** `ReactiveFormsModule` is an Angular module that exports all the necessary directives and providers required for building reactive forms (like `formGroup`, `formControlName`, etc.). It must be imported into the module where your components that use reactive forms reside, typically `app.module.ts`.

**Q5: What does the `*ngFor` directive do in this experiment?**
**A5:** The `*ngFor` directive is used to iterate over the `items` array in the component class. For every object in the array, it dynamically generates an `<li>` element in the DOM, allowing us to display the list of all added items on the page.
