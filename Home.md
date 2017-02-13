# State of the Union

This is currently a living document to help me plan out the development and architecture of the SDK.

In the existing SDK there are several areas of focus:

* Authentication
* Models
* Validators
* Service
* Queries
* Meta

This allowed for a more composited approach throughout the API. For example its possible to validate an IP address before submitting it for a request. Its also possible to authenticate without performing a query. In fact the authentication module is completely separated from the core SDK such that once you have a session token, you no longer touch that part of the SDK at all.

# 2.0

The major shift I want to make for 2.0 is a move to Swift 3. This will remove a lot of boilerplate code for things like thread-safety, copies and use of the Objective-C runtime. 

This will also allow me to introduce advanced Swift features such as Generics, Error Handling and more.

The plan is to focus on the areas above in-order, with some slight architectural changes:

* All models will now be Swift structs.
* Swift features will be used to enhance the API. E.g. enums, associated values, error handling, generics etc...


> I'm still undecided on how I will handle Meta info. I feel that a more Swift-y approach could be found here.

The SDK update will be developed using BDD -- making use of the Quick and Nimble libraries.