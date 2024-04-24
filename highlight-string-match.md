Determine the longest string to make sure you compare every character.
Iterate through each character of both strings.
If characters at the same position in both strings are the same, append them to a result string without any styling.
If they are different, wrap the character from the first string in a <span> tag with a class that applies the red color styling.
If one string is longer than the other, append the extra characters wrapped in the <span> tag.






<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>String Comparison</title>
<style>
.diff { color: red; }
</style>
</head>
<body>

<div id="comparison"></div>

<script>
function compareStringsAndHighlight(str1, str2) {
    let maxLength = Math.max(str1.length, str2.length);
    let result = "";

    for (let i = 0; i < maxLength; i++) {
        let char1 = str1[i] || ""; // Get the character or an empty string if it doesn't exist
        let char2 = str2[i] || ""; // Same as above, for the second string

        if (char1 !== char2) {
            // Characters are different, wrap in span with diff class
            result += `<span class="diff">${char1}</span>`;
        } else {
            // Characters are the same, no wrapping required
            result += char1;
        }
    }

    return result;
}

// Example usage:
let string1 = "Hello World!";
let string2 = "H3llo Warld!";

document.getElementById("comparison").innerHTML = compareStringsAndHighlight(string1, string2);
</script>

</body>
</html>
