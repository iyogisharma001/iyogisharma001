<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="A whiteboard headed Yogesh. A nested-loop Two Sum is typed out, circled in red with the note 'O(n²), can you do better?', then rewritten with a hash map and marked O(n).">
</picture>

I'm an ECE undergrad at BIT Mesra (class of 2028) who ended up on the server side of things. I'm looking for a **software engineering internship, May to July 2027**.

[Portfolio](https://yogesh-sharma-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/yogesh-sharma-597466325/) · [LeetCode](https://leetcode.com/u/CodeZenith01/) · [i.yogisharma5@gmail.com](mailto:i.yogisharma5@gmail.com)

## Things I've built

**[Whiteboard](https://github.com/iyogisharma001/ai-mock-interview-platform)** · [try it](https://ai-mock-interview-platform-neon.vercel.app)<br>
A voice interviewer that watches you code and cuts in when your approach is too slow. The board above is its job description. 1,137 problems; Python, JavaScript and C++.<br>
<sub>React, Node.js, Socket.io, Redis, BullMQ, MongoDB, Docker, Gemini</sub>

**[SWE-Sentinel](https://github.com/iyogisharma001/SWE-Sentinel)**<br>
Reads a pull request, writes tests for it, and runs them on the code before and after the change. It reports evidence and leaves the decision to a human.<br>
<sub>Python, FastAPI, LangGraph, Tree-sitter, Docker</sub>

**[Seatline](https://github.com/iyogisharma001/ticket-booking-engine)**<br>
A ticket booking engine for the moment everyone clicks the same seat: timed holds, a flash-sale waiting room and payments that are safe to retry.<br>
<sub>TypeScript, Express, PostgreSQL, Redis, RabbitMQ</sub>

**[ShopSphere](https://github.com/iyogisharma001/mern-ecommerce-backend)** · [visit the store](https://mern-ecommerce-frontend-eight-psi.vercel.app) · [frontend code](https://github.com/iyogisharma001/mern-ecommerce-frontend)<br>
An online store with Stripe checkout, Google sign-in and an admin dashboard.<br>
<sub>React, TypeScript, Express, MongoDB, Redis, Stripe</sub>

## Interview me

Pick a question. The answers come from the code above.

<details>
<summary><b>Two people click the same seat at the same instant. Who gets it?</b></summary>

Whoever gets the lock first. Redis turns the second person away quickly, but PostgreSQL has the final say, and still does if Redis is down: the booking locks the seat rows with `SELECT … FOR UPDATE` and checks their status before writing. Rows are locked in `seat_id` order, so two people picking overlapping seats can't deadlock each other.

[Read the code](https://github.com/iyogisharma001/ticket-booking-engine/blob/main/src/services/booking.ts)

</details>

<details>
<summary><b>A customer pays, then closes the tab. Do they still get their order?</b></summary>

Yes, and only one. An order can be created by the browser or by Stripe's signed webhook, whichever arrives first. A unique index on the payment ID stops the second one, and stock comes down exactly once. The server also works out every price itself, so editing the total in devtools does nothing.

[Read the design notes](https://github.com/iyogisharma001/mern-ecommerce-backend#engineering-highlights)

</details>

<details>
<summary><b>You run code from strangers. What stops them from wrecking the server?</b></summary>

Every run gets its own Docker container, deleted afterwards. It has no network, 128 MB of memory, half a CPU, a read-only filesystem, no root, and five seconds to live. Expected answers never enter the container, so a submission can't peek at them.

[Read the sandbox](https://github.com/iyogisharma001/ai-mock-interview-platform/blob/main/server/src/services/sandboxEngine.js)

</details>

<details>
<summary><b>An AI wrote the test. Why should anyone trust it?</b></summary>

By default, nobody should. A generated test counts only if it fails on the old code and passes on the new code. If it passes on both, it proves nothing about the change, and the report says so.

[Read how it's classified](https://github.com/iyogisharma001/SWE-Sentinel#evaluation-metrics)

</details>

## Also on the board

- **Building now:** HireSafe, an AI agent and Chrome extension that spots fake job and internship offers aimed at Indian students.
- **Data:** found where a bank was losing [a fifth of its customers](https://github.com/iyogisharma001/bank-customer-churn-analysis), using SQL and Excel, plus a churn model in Python.
- **Learning in public:** working through [autograd, tokenizers and GPT-2](https://github.com/iyogisharma001/neural-networks-gpt2-language-models), one notebook at a time.
- **Competing:** finalist at the SEBI Securities Market TechSprint, Global Fintech Fest 2026 (top 150 of 3,000+ registrations). 1,000+ DSA problems solved, Pupil on Codeforces.
- **Away from the keyboard:** campus gold in arm wrestling and the 400 m, and state-level wrestling.
