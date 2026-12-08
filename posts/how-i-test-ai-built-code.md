I build most of my projects by directing AI tools. I describe what I want, the AI writes the code, and my job becomes checking that it really works. Generated code looks finished more often than it is, so testing is the part I spend the most care on.

## 1. Run it, don't just read it

Reading generated code is slow, and it's easy to convince yourself it's right. Run the feature, click through the main path, then try the input that should fail. Behaviour tells you more than the code does.

## 2. Turn the request into a checklist first

Before asking for code, write what "done" means in plain sentences, one line per requirement. When the AI finishes, check each line. Missing requirements cause more failures than obvious bugs do.

## 3. Test the edges the AI skips

AI output is usually good on the happy path. Test empty inputs, very long text, a second user, a page refresh in the middle of a form, and a slow network.

## 4. Check the summary against the code

AI summaries can describe a fix more confidently than the code shows. When it says "fixed" or "all tests pass," open the diff and run the test yourself.

## 5. Send bugs back with the facts

When something breaks, write down the input, the actual output and the expected output, then send that to the AI. A vague "it doesn't work" gets a vague fix.

## 6. Ask for one change at a time

A large generated change is hard to review, and a broken step is hard to find. Small steps with a check after each one are slower to type and faster to finish.

## Why this matters

AI makes building fast. Testing decides whether the result can be trusted. My role is to direct the AI, decide what good looks like, and check the work against it.
