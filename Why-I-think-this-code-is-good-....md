## The Bad ...

* Personal project: reduced capacity for deep focus and time spent
* Teaching myself Redux means this project is likely to contain mistakes or poor architectural choices until conventions and best practises are learned/absorbed
* No clear UX planning, just requirements + code

## The Good ...

### Documentation

* I have wiki documentation to remind myself of what my goals are and early architectural choices
* I can easily leave the project and pick it up again after a few months without struggling to remember what the code was supposed to do
* The code is readable and can be code-reviewed by outside parties without requiring a learning curve
* This project could easily be made open-source if required

### Code Conventions

* The SCSS so far uses BEM, and will be refactored to use a more obviously atomic structure: it's clean and easy for other devs to read and modify
* ES6 means the React JS is short, clean, and readable
* Method names are considered carefully, in order to maximise human-readable code (eg. `if(this.taskTypeIsUsed`)
* Testing will have a heavy focus on unit tests, with other types of testing being considered when the product itself has more polish: unit testing with React/Enzyme/Jest is really fun!