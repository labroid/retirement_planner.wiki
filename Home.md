# Retirement Planning Tool
These are rough thoughts on features and implementation of a retirement planning tool. The Feature Set section has three sections for minimum, target, and stretch goals for the tool. The Architecture section is thoughts on approach.  Comments are appreciated on any/all. Thanks!
# Feature Set
## Minimum Feature Set
### Financial
* Consolidate and dashboard investments/assets/cash flows
  * Show Net Worth
  * Show allocation of assets (Qualified/Unqualified, Asset type (cash, equity, bond...))
  * Show actual vs planned allocation
* Use lifetime estimation to project retirement position
* Support a wide array of [financial instruments](#financial-instruments)

* Project lifetime Net Worth, showing all amounts in Net Present Value, incorporating
  * Interest, payments, etc. associated with instrument
  * Required Minimum Distributions
  * Taxes
### UX
* Data entered manually via CSV (from spreadsheet), database editor, or similar
* Graphical output of projections
### Environment
* Jupyter Notebook, Python, possibly adjunct tools (like database viewer).  This implies it needs an installed environment to run - e.g. easy for Paul, maybe not so much for Rhana and Susie…
* Possible CLI for data entry/analysis
* Personal data kept locally separate from application

## Target Feature Set
All of Minimum Feature Set plus:
### Financial
* Monte-Carlo projections of
  * Interest rates
  * Equity returns
  * Bond returns
  * Automatic updates of listed holdings
### UX
* Dashboard-style interface for results
  * Maybe inputs via UI (‘sliders’?)
### Environment
* Likely a mix of tools, evolving as we get to final product
  * Target browser UI for dashboard for no-install accessibility
  * Possibly still CLI for data entry
## Stretch Feature Set
All of Target Feature Set goals plus:
### Financial
* Monte Carlo of end-of-life, or other personal parameters
* Automatic portfolio optimization - or at least a heat map of investment options
* Consideration of investment for beneficiaries
### UX
* Forms for data entry
* Data extraction from external sources (e.g. from brokerage reports)
* Interactive analytic tools (e.g. sliders for stock/bond ratios)
### Environment
* All browser-based UI, likely served from cloud (local possible - maybe Docker)
## Financial Instruments
* Supported financial instruments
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
  * Each of the above also gets attributes of:
    * Institute
    * Account
    * Qualified?
    * Include in Net Worth?
    * Taxable?
    * Deferred Tax?
# Implementation
I propose the following, open to discussion as always:
* Separate data model, UX, analytics
  * Analytics (e.g. asset grouping, projections, Monte Carlo, etc.) to be pure Python functions. Optionally to be usable from command line (or wrappable) and useful in Jupyter or an application.
  * Data: persisted in a single file (e.g. a single-file database or pickle or equivalent) separate from application so it can be private, saved/backed up by user, and possibly encrypted (though there should be no sensitive information in it)
* UI implementation in Python is always a point of friction. I have reviewed the latest offerings, and they are all painful. If you have a UI you are good with and like, please let me know. The most attractive so far are pyscript (allowing Python in the browser without javascript) and HTMX (which is a “pure” HTTP-style architecture with no javascript).  Pyscript offers the advantage of all computation being in the browser so data never leaves your machine, however the framework is quite young and not yet stable (but maybe *stable enough* if our app is simple). HTMX is the opposite: Everything is rendered on the backend, and this allows a single-point of state management. This is much easier to debug and synchronize compared to javascript library methods (like vue.js or react.js). Native window-style approaches (like tkinter) require nearly as much UI tomfoolery but don’t provide web-native UI (or work on a phone or tablet), and thus maintain the need for users to have a development environment running.  My leaning right now is to use HTMX - I will likely try a couple of sample UIs for this app to explore the capabilities and see how hard it is.

App architecture likely a MVVM type, as that seems to work well with all these approaches and seems to be the current ‘favorite’ in industry.



# Architecture 
Diagram goes here

* Pluggable architecture. 
  * If you like working with Classes, we can use abstract base classes to automatically register instruments classes
  * If you like to stay functional, we can register instrument functions with a decorator - your call. I used to use classes heavily, but have been trying to move toward all functional programming lately given the ability to better parallelize and isolate. But I'm flexible
  * Either way, we will likely use instrument attributes to determine execution order
* Financial instruments and processing modules should stateless, and generate results based on provided instrument parameters and date
* Time period for future projections should be arbitrary so we can change it; start with 1 month

Data models (thoughts in progress - this will probably become its own section or a data relationship diagram)
![](https://github.com/labroid/retirement_planner/blob/main/Documentation/DataModel.drawio.svg)
* Dict of instruments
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

Perhaps a Data Flow Diagram as well....

### Persistence
Options (all of these are single-file implementations):
* Pickled object (or equivalent)
* SQLite: if so, likely via an abstraction layer and ORM (e.g. SQL Alchemy)
* JSON file


# Development

Github’s codespaces seems like a pretty neat thing for shared development, so I might play with that in the next couple of days. I’ll also ask Susie how they use github for team development as I’ve only ever used it for my own repos.

So far Susie has told me to put my documentation in this wiki, and to put some development steps in "Actions", so I'll do that to start

I've had a positive experience with TDD (test driven development) in the recent past, so will start with TDD Actions - if it doesn't work out we can do traditional "just code it" approach :-)
