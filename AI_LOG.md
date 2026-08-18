# AI Log

I used ChatGPT as an implementation assistant for architecture planning, scaffolding, documentation wording, and review of edge cases. I used AI to help keep the project small enough to finish while following the brief's database-driven configuration requirement.

One important limitation of AI-generated code is that a generic estimator implementation can accidentally put questions or pricing rules in the frontend. I reviewed the design against the assignment's hard constraint and kept configuration in MongoDB, exposed it through the API, and kept calculation logic in the server. I also changed validation and authentication handling rather than blindly accepting generated examples.

I wrote and substantially reviewed the calculation layer, API boundaries, persistence models, owner update flow, and documentation so the submitted code can be explained and modified during review. I would run the application locally, test public estimation and owner updates, and verify the deployed URLs before submission.
