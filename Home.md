# Goal: set up the IT infrastructure necessary for ongoing Sustainability data collection and reporting. Design for flexibility w.r.t. to a new SCP manager's work-flow (i.e. portability).
1. Establish a project wiki which will act as the Single Source of Truth for documentation of methods, source code, revision control, reporting/data-visualization, and project tracking.
   - In principle, this is as simple as signing up for a GitHub page (which elegantly provides all items listed and happens to be precisely what you're reading this on!).
   - In practice, there may be barriers w.r.t. bureaucracy and security to doing this above-board. The web team already uses it, so I'm quite hopeful. Styling might be an issue as well.
2. Complete a formal, ontological specification of the problem domain for database architecture and documentation.
   - This is largely complete, though revising/expanding it may be useful.
3. Build a database according to spec.
   - At least three potential above-board, options exist---more on this next week.
   - There are two options for incorporating stuff from my research database, the first being decidedly below-board:
     + Find server hosting and install/adapt/build-out my database technology on it (i.e. develop an experimental research database).
     + Explore options for retrofitting a standard database with my tech.
       - This may be achievable above-board---I'll know more after meetings next week.
       - I have prototype work based on this approach, but nothing involving the two databases living on different machines, which this approach would entail (this may not be as challenging as it sounds).
4. Set up a basic management interface.
   - There will be nothing "user-friendly" about this. It needs to be a power tool (sort of like the MS Access UI).
     + N.B. these interfaces often /seem/ to be less straightforward compared to ad hoc spreadsheet systems, but really just make hidden, inevitable complexity plain. I.e. they are a necessary evil for sustainable data management.
   - These are generally easy to set up and swap out if the new SCP manager hates the chosen one (I've installed several on various platforms already).
   - Use of my research in 3. would add (depending on compatibility and usability requirements, possibly substantial) additional complexity to this step.
   - Upcoming meetings will shed light on possible options here.
5. Write algorithms for generating usage and GHG statistics (i.e. do the math).
   - Shengyin has existing work on this, plus the calculations are pretty straightforward if the data is in order.
   - The SCP manager can pull data from the management interface without a lot of specialized knowledge (or ask I.T. if we go with SQL) and the statistical algorithms aren't much more complicated than really basic Excel formulas.
     + I'd argue they're actually easier to understand since, instead of typing stuff like 'A4:A100 * B5:100 / D23,' you type 'cost * rate / sq_ft' (makes things much more straightforward for other people too).
6. Dynamically feed output from 5. to a (terse, user-unfriendly) reporting site/wiki.
   - Again, GitHub provides an easy way to do this (and again I've already done it: https://github.com/scourtier/mnhs-sustainability/blob/master/migration/audit.ipynb)
7. Give me a shot at prettying up and adding commentary to the result of 6., have the new SCP manager do it, have the web team and/or marketing help, or some combination.

## Comments
- There's no actual data collection/population in the above. I can do it in parallel and migrate it whenever. If permitted, I'd like to make an impassioned attempt at obtaining data less painfully before I spent hours typing in invoice data, merging old spreadsheets, and picking apart all the input oddities in the existing data.
- Any infrastructure meeting these specs will be "state of the art," and, despite the fact that it would be trivial to dump it all into Google Docs, Google Sheets, and Microsoft Project when it's all said and done (though very much not the other way around), I would argue that a potential manager's desire to do so should be interpreted as a red flag. I'm pretty certain that if Shengyin had been confronted with a system like this when she were hired, getting up to speed with everything necessary to be productive would have taken her very little time.
- This stuff is all SOP in software development---a discipline of extremely complex systems and constant turnover. MNHS can't rely on staff hanging around for 20yrs anymore, so this kind of approach is going become more and more critical IMO.