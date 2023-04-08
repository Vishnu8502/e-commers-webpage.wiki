
// Get the button element from the HTML document
const button = [document.querySelector](http://document.queryselector/)('button');

// Add a click event listener to the button
[button.addEventListener](http://button.addeventlistener/)('click', () => {
  // Get the input element from the HTML document
  const input = [document.querySelector](http://document.queryselector/)('input');

  // Get the value of the input element and display an alert with the value
  alert(`You entered: ${[input.value](http://input.value/)}`);
});