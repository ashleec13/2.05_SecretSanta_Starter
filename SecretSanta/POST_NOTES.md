# POST Notes

These are short study-note drafts written with AI assistance. Read them, check them against the final Apps Script, and rewrite them in your own words before turning in the assignment.

## 1. How is a GET request different from a POST request?

A GET request asks a server to send information back, such as asking the sheet who one participant is buying for. A POST request sends information to a server, such as sending the new matches and exchange rules to the sheet.

## 2. What is the body of a fetch() request, and why does it need JSON.stringify()?

The body is the information sent in the request. In this project it should contain the pairs and rules; `JSON.stringify()` turns the JavaScript object into JSON text so the server can read it.

## 3. What does doPost(e) do with the data you send?

In this project's `Code.gs`, `doPost(e)` reads the request text from `e.postData.contents` and parses it as JSON. It clears older match rows, adds one spreadsheet row for each giver and receiver with the four rules, and returns a JSON response.

## 4. How does your page know the data was saved?

The page should read the response returned by the Apps Script and check that its `result` value is `"success"`. In this project's `Code.gs`, that response is returned after the rows have been written; the page should show success results only after it receives and checks that response.

## Links used

- Google Apps Script documentation: https://developers.google.com/apps-script/guides/web
- Fetch API documentation: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
