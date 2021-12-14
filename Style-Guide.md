# TAGE Style Guide
Style Guide for Text Adventure Game Engine

### Basic Formatting
* Tab = 4 spaces
#### Date/Time
In code, dates should be international format (Day/Month/Year) with 2 digit day, 3 character Month (ALL CAPS), 4 digit year (01DEC2021)

Time should always be referenced as a 24 hr clock with no AM/PM appended 1:32PM = 13:32, When typing a date time group, the time should come before the date. 9:28 AM on the 14th of December 2021 would be written as 09:28 14DEC2021.
### Naming Conventions
* Classes - Classes will be in PascalCase ex. `MapTile()`
* Functions - Functions will be in snake_case ex. `draw_title_screen()` or `MapTile.intro_text()`
* Variables - Variables will be in camelCase ex. `errorMsg`
* Constants - Constants will be in UPPER_CASE
* Private Functions - Private Methods will be in snake_case appended with '__' ex. `__add_spawn_item()`

### Commenting
Classes, Functions, and Modules will have docstrings explaining simple purpose and use, users should view the code reference for in-depth information.

Comments should be used in code to help identify flow and thought process. inline comments should have two(2) spaces between the code and `#`
