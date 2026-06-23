Flutter Checkbox Widget Demo
Description

This Flutter project demonstrates how the CheckboxListTile widget can be used to create a simple task management application. The demo simulates a daily to-do list where users can mark tasks as completed and track their progress through a completion counter.

Widget Demonstrated: CheckboxListTile

CheckboxListTile is a Flutter widget that combines a Checkbox and a ListTile into a single interactive component. It allows users to select or deselect options while displaying descriptive text alongside the checkbox.

Three Properties Demonstrated
1. value
value: tasks[index].completed,

Controls whether the checkbox is checked or unchecked.

true displays a checked checkbox.
false displays an unchecked checkbox.
Useful for storing task completion status, user preferences, or form selections.
2. activeColor
activeColor: Colors.green,

Controls the color of the checkbox when it is selected.

Changing the value changes the checkbox color.
Helps match application branding and improve visual feedback.
Useful for emphasizing completed tasks or selected options.
3. title
title: Text(tasks[index].title),

Displays the text associated with the checkbox.

Defines the label shown next to the checkbox.
Helps users understand what option or task they are selecting.
Useful for task lists, settings pages, and forms.
How to Run the Project
Clone the repository
git clone https://github.com/Aurore5-U/Widget.git
Navigate into the project folder
cd checkbox_demo
Get dependencies
flutter pub get
Run the app
flutter run
Technologies Used
Flutter
Dart
Material Design
Demo Scenario

The application demonstrates a simple Daily Tasks Tracker where users can:

Mark tasks as completed
Unmark completed tasks
View the number of completed tasks
Interact with CheckboxListTile widgets in a realistic to-do list scenario
Presentation Date

In-class presentation date: 23/06/2026