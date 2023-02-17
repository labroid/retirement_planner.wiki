# Retirement Planning Tool
These are rough thoughts on features and implementation of a retirement planning tool. The Feature Set section has three sections for minimum, target, and stretch goals for the tool. The Architecture section is thoughts on approach.  Comments are appreciated on any/all. I suggest we use the “suggesting” mode and marking this document directly so we can accept/discuss changes and ideas.  Thanks!
# Feature Set
## Minimum
### Financial
Consolidate investments/assets/cash flows
* Present Value Net Worth view
* Distribution of Assets
* Actual vs planned allocation
* Use lifetime estimation to project retirement position
Supported financial instruments
* Simple interest savings (Present Value, interest rate)
* Mortgages (PV, interest rate, payment, years remaining)
* Securities
* Stocks (shares held, symbol)
  * How to handle dividends? Usually changes cash or shares on reinvestment
* Bonds (shares held, symbol, maturity, taxable)
* Annuities - including retirements, SSA (start date, period, payments/ periods)
* Lump sum income/expenses (amount, dates)
* Home sale/purchase
* Do we trigger auto insurance income on death of a spouse?
* Periodic income/expenses (amount, periods, start date, end date)
  * Charity
  * Travel
  * Anticipated medical
  * Insurance
Each of the above also gets attributes of:
* Institute
* Account
* Qualified?
* Include in Net Worth?
* Taxable?
* Deferred Tax?
Project lifetime Net Worth, incorporating
* Interest, payments, etc. associated with instrument
* Required Minimum Distributions
* Taxes

### UX
Data entered manually via CSV (from spreadsheet) or via database editor

Graphical output of computations

### Environment
Jupyter Notebook, Python, possibly adjunct tools (like database viewer).  This implies it needs an installed environment to run - e.g. easy for Paul, maybe not so much for Rhana…

Possible CLI for data entry/analysis

Personal data kept separate from application

## Target
All of minimum plus:
### Financial
Monte-carlo projections of
* Interest rates
* Equity returns
* Bond returns
* Automatic updates of listed holdings
### UX
* Dashboard-style interface for results
  * Maybe inputs via UI, maybe exploratory ‘sliders’ via UI
### Environment
Likely still a mix of tools
* Target browser UI for dashboard for no-install accessibility
* Possibly still CLI for data entry
## Stretch
All of Target goals plus:
### Financial
* Monte carlo of end-of-life, or other personal parameters
* Automatic portfolio optimization - or at least a heat map of investment options
* Consideration of investment for beneficiaries
### UX
* Forms for data entry
* Data extraction from external sources (e.g. from brokerage reports)
* Interactive analytic tools (e.g. sliders for stock/bond ratios)
### Environment
All browser-based UI, likely served from cloud (local possible - maybe Docker)
# Architecture
I propose the following, open to discussion as always:

Separate data model, UX, analytics

Analytics (e.g. asset grouping, projections, Monte Carlo, etc.) to be pure Python functions. Optionally to be usable from command line (or wrappable) and useful in Jupyter or an application.

Data: persisted in a single file (e.g. a single-file database or pickle or equivalent) separate from application so it can be private, saved/backed up by user, and possibly encrypted (though there should be no sensitive information in it)
UI implementation in Python is always a point of friction. I have reviewed the latest offerings, and they are all painful. If you have a UI you are good with and like, please let me know. 

The most attractive so far are pyscript (allowing Python in the browser without javascript) and HTMX (which is a “pure” HTTP-style architecture with no javascript).  Pyscript offers the advantage of all computation being in the browser so data never leaves your machine, however the framework is quite young and not yet stable. HTMX is the opposite: Everything is rendered on the backend, and this allows a single-point of state management. This is much easier to debug and synchronize compared to javascript library methods (like vue.js or react.js). Native window-style approaches (like tkinter) require nearly as much UI tomfoolery but don’t provide web-native UI (or work on a phone or tablet), and thus maintain the need for users to have a development environment running.  My leaning right now is to use HTMX - I will likely try a couple of sample UIs for this app to explore the capabilities and see how hard it is.

UI architecture likely a MVVM type, as that seems to work well with all these approaches and seems to be the current ‘favorite’ in industry.

### Persistence
Options (all of these are single-file implementations):
* SQLite: very probably via an abstraction layer and ORM (e.g. SQL Alchemy)
* JSON file
* Pickled object (or equivalent)

Data models (thoughts in progress - this will eventually be in Github?)

Data will be interpolated/extrapolated on a monthly basis. 
Can we get away with simply 12 units per year, or should we use the first/last of the month?

# Architecture diagram
Goes here

Dict of instruments
* Name: str
* Broker: str
* Acct #: str
* Type
* List of holdings
* Type
* Symbol
* Interest rate
* Qualified
* Taxable
* Charitable (e.g. don’t show in Net Worth)
* Primary key: Broker:account


# Development

I will set up a github project and share it. We can work the architecture/code there via comments in code, unless you have a better idea.  Maybe even put this document there? (I’ve never tried to put a Google Doc in github.

Github’s codespaces seems like a pretty neat thing for shared development, so I might play with that in the next couple of days. I’ll also ask Susie how they use github for team development as I’ve only ever used it for my own repos.

So far Susie has told me to put my documentation in this wiki, and to put some development steps in "Actions", so I'll do that
