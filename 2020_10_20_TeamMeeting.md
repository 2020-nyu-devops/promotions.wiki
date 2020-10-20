# Sprint 1 Standup

Product Owner: Sukumar

Scrum Master: Ling-I

Scrum team: Vicky, Nellie, and Kristin

Professor Rofrano also attended this meeting.

## Meeting Notes

* If we see something we don't like in the Done column, open a new issue with the story that fixes it
* 3 issues left!
* Question about multiple query parameters -- single parameters working but not sure how to proceed with multiple. Professor recommends making an array of test data and testing to see if those work first
* Prof. recommends adding a `finder` class method to find all the records in the product table that iterates over and finds `where ID is in <array of IDs>` -- gives back array of promotions
* What is missing -- promotions and products are bi-directional relationship. Might add that products are associated with promotions in our model. Look up SQLAlchemy Bidirectional Relationships (and M:N relationships too)
* 95% coverage needed for all credit, we have that for our `service.py` file (as of now), but 92% coverage for `models.py` and 81% for `__init__.py` 

## Action Items

- [ ] 3 stories left to do! Claim them before EOD and do them before 12pm tomorrow (to allow merging before class)
- [ ] Get coverage to 95%, add tests --> add a story to add more test coverage and add detail about what areas need more coverage