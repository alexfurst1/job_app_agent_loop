# Design Doc

## Criteria

needs:
- autonomously find job postings, parse them, tailor resume, and create cover letter that sounds like me, and fill out application
- must let me edit and eview posting, resume, and cover letter, and final job application before submission
- must log all fetched, reviewed, and applied to jobs

wants:
- mobile app connection so i can edit, review, and maintain loop on the go
- caching for prompts, tailoring resumes, creating cover letters

## Constraints
- can't go over $50 in monthly token usage
- this is not a business, this is a personal project

## Loop

1. Search - JobSpy (python library) 
2. parse posting - claude 
3. tailor resume - claude
4. create cover letter - claude
5. stop for human edit and review
6. fill out job app - claude agent loop
7. stop for human edit and review
8. submit application
9. log

## Architecture

jobspy fetch job -> postgres database -> job posting parse LLM call -> JSON file(?), saved back to postgres database -> tailor resume LLM call & create cover letter LLM call -> BOTH JSON saved to postgres -> human edit / review -> fill out job app LLM tool call -> stop for human edit / review -> submit job app-> log 

docker, and docker compose for postgres setup

## Open Questions

- how am i going to log everything here
- should I waste tokens on having claude submit the application or do it manually?
     is manual even possible?
- is editing the LLM's filled out job app possible manually
- 

## Open Questions that have been answered and decided on

- there will be both a manual and automatic way to edit tailored resumes and cover letters using input()