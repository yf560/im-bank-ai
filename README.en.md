[한국어](README.md) · **English**

# iM your mate · In-app AI for iM Bank

**If my balance is on the home screen, when do I need AI?**

**[Read the report · PDF, 3 pages in Korean](https://github.com/yf560/im-bank-ai/blob/main/im-your-mate.pdf)** · [Team repository](https://github.com/Seongmin1223/iM_Your_Mate)

![Choose a character, open the housing loan topic and review the prefilled draft](images/mate-en.png)

*This prototype was produced as a team project in the 2026 Future Tomorrow Youth Work Experience Program (미래내일 일경험, 프로젝트형).*

“Should I switch from monthly rent to a lump-sum deposit lease?” Finding the loan menu only gets a renter so far. They still need to compare rent with loan interest and check the lease before signing.

Our team reviewed eight financial AI services in Korea and abroad alongside the existing iM Bank app. We proposed keeping familiar controls for tasks such as transfers and balance checks, and using AI to help people weigh options and prepare an application.

In the rental deposit loan flow I built, the draft reuses information from the conversation and shows where customer consent and bank review are required.

| Stage | What I built |
| --- | --- |
| Prepare | [Reuse income information from the conversation](https://github.com/Seongmin1223/iM_Your_Mate/commit/a40c35f) and let the customer fill in missing details. |
| Review | [Draft forms for rental deposit loans and savings-backed loans](https://github.com/Seongmin1223/iM_Your_Mate/commit/e30203c) show what the assistant can prepare and ask for consent. |
| Track | [A progress tracker](https://github.com/Seongmin1223/iM_Your_Mate/commit/ea7ed6a) separates AI preparation, public agency verification, and bank review. |

All accounts and loan terms are examples. The prototype does not submit applications or make lending decisions.

## What to test next

When a draft is ready, do customers think the bank has received their application? Page 3 of the report outlines a proposed usability test.
