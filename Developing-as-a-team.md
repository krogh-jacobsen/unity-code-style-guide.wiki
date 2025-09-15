## Developing as a Team

> *"Any fool can write code that a computer can understand. Good programmers write code that humans can understand."*  
> — **Martin Fowler**, author of *Refactoring*

No developer is an island. As the technical needs of your game application grow, you’ll need help. Inevitably, you’ll add more team members with diverse skill sets. **Clean code** introduces coding standards for your ever-expanding team so everyone is on the same page. Now everybody can work on the same project with a more uniform set of guidelines.

Before looking into the specifics of code style guides, let’s revisit some general, style-agnostic rules to help you scale up your Unity development.

---

### KISS — *Keep It Simple, Stupid*

Let’s face it: Engineers and developers can overcomplicate things, even though computing and programming are hard enough. Use the **KISS** principle as a guide for finding the simplest solution to the problem at hand.

There is no need to reinvent the wheel if a proven and simple technique solves your challenge. Unity already includes numerous solutions in its **Scripting API**. For example:

- If the existing **Hexagonal Tilemap** works for your strategy game — use it.
- If **`UnityEngine.Pool`** solves your object pooling needs — use it.

> The best code you can write is no code at all.

---

#### The KISS Principle in Perspective

Quotes on simplicity from across history:

- *"Simplicity is the ultimate sophistication."* — **Leonardo da Vinci**
- *"Make simple tasks simple!"* — **Bjarne Stroustrup**
- *"Simplicity is a prerequisite for reliability."* — **Edsger W. Dijkstra**
- *"Everything should be made as simple as possible, but no simpler."* — **Albert Einstein**

In programming, this means keeping your code as **streamlined** as possible and avoiding unnecessary complexity.

---

### YAGNI — *You Aren’t Gonna Need It*

The related **YAGNI** principle instructs you to implement features **only as you need them**. Don’t build for hypothetical future features you *might* need someday.  

Focus on the **simplest thing that works right now**, and build from there.

---

### Don’t Code Around the Problem

The first step in software development is understanding **what you are trying to solve**. Too often, developers:

- Jump into writing code without grasping the real problem.
- Apply quick fixes that mask deeper issues.

**Example:**  
If you fix a Null Reference Exception by adding an `if-null` check without considering why the object was null in the first place, you may be hiding a more serious design flaw.

> Investigate the **root cause** rather than applying a band-aid solution.

---

### Improve Incrementally, Every Day

Clean code is an **iterative process**. Enforce the mindset that **code cleanup** is part of daily development, not an afterthought.  

Most broken or messy code starts as functional — it evolves into a mess over time. Your codebase is like a living organism that **requires constant maintenance**.

---

### Make It Good, Not Perfect

Don’t chase perfection at the cost of shipping features. When your code meets production standards:

- Commit it.
- Move on.
- Come back to refactor **only if** it provides a real benefit.

Balancing **new functionality** with **code maintenance** is a core skill.

---

### Plan, But Adapt

As **Andy Hunt** and **Dave Thomas** say in *The Pragmatic Programmer*:  
> "Rather than construction, programming is more like gardening."

Software development is **organic**, not rigid like architectural design. Plans will change, requirements will evolve, and unexpected refactoring will be necessary — just like pruning and transplanting plants in a garden.

---

### Be Consistent

Once you decide on a solution for a specific problem, **apply the same approach** across:

- Class and method naming
- Code casing
- File and folder organization
- Resource structuring

> A **team-agreed style guide** is essential. Consistency is a long-term investment.

---

### It Takes a Village

As **Robert C. Martin** (“Uncle Bob”) puts it:  
> "Clean and simple is not the same as easy."

Clean, maintainable code takes **effort** from every team member. Without ongoing attention, your codebase will naturally become cluttered.

Everyone on the team is responsible for:

- Following the style guide
- Avoiding unnecessary complexity
- Cleaning up code when needed

---

> *"There are only two hard things in Computer Science: cache invalidation and naming things."*  
> — **Phil Karlton**, software engineer
