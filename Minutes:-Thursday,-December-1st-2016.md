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