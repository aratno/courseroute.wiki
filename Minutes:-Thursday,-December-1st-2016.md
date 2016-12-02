# Goals
- Get a GitHub repository set up

# Steps
- Python fetcher for course corpus (make sure it's .gitignore'd)
    - URL:
```
https://timetable.iit.artsci.utoronto.ca/api/courses?org=&code=CSC&section=&studyyear=&daytime=&weekday=&prof=&breadth=&online=&waitlist=&available=&title=
```
- Convert JSON into minimal graph structure (omitting irrelevant fields)
    - Process wildcards, English descriptions
- Write a naïve algorithm for course dependencies of a given course code
    - Viable path checking, etc.

# Interfaces
- Handholding vs. direct
- As a student, can I favorite a course?
- Favoriting a professor, etc.

# Summary
Today we found an API endpoint that supplies the raw JSON course information. It has everything from course codes, to offering dates, to meeting times and rooms. This is great - we don't have to worry about parsing things out now. But there is more work to be done, mostly regarding graph modeling and appropriating the data we have.