# Project proposal

BST260 Teaching Team, Fall 2026

## Research question

How does having a restrictive handgun waiting-period law in effect
relate to the state firearm mortality rate?

This question is motivated by evidence that handgun waiting periods are
associated with fewer firearm deaths ([Luca et al.
2017](#ref-Luca2017)), and that mandatory handgun purchase delays are
associated with lower homicide and suicide ([Edwards et al.
2018](#ref-Edwards2018)). The exposure comes from `gunleg`. The outcome
comes from `cdcfiremort`.

## Unit of analysis and population

The unit is the state-year. The population is the 50 states and the
District of Columbia in the years present in `cdcfiremort`: 2005 and
2014–2024. That is 51 jurisdictions and 12 years, 612 state-years.
Mortality rates for 2006–2013 are not in the file and will not be filled
in.

## Exposure

The exposure is binary. It equals 1 when a restrictive waiting period
that covers handguns is in effect in that state on July 1 of that year,
and 0 otherwise. July 1 avoids counting a law as in effect for a whole
year when it starts late in the year.

Records are those with `Law.Class == "waiting period"` and
`Handguns.or.Long.Guns` equal to `handgun` or `handgun and long gun`.
Within each state they are ordered by effective date. A restrictive
implementation turns the law on, a restrictive modification leaves it
on, and a permissive repeal turns it off. Effective year, month, and day
are present for every waiting-period record.

Seven states have no waiting-period record: Delaware, Minnesota, Nevada,
Ohio, South Carolina, Utah, and Virginia. They are coded 0 in every
year. A missing record here means the database lists no such statute, so
it is coded unexposed rather than treated as missing. A blank
supersession date is not imputed; the on/off status comes from the
sequence of changes above.

## Outcome

The outcome is `Death.Rate` in `cdcfiremort`. It is continuous, and it
is present for all 612 state-years.

## Confounders

Adjustment is limited to state and year, chosen before looking at the
association. State accounts for stable differences across states, such
as long-run differences in gun ownership and economic conditions. Year
accounts for shocks shared by all states in the same year. Age, poverty,
and other gun laws are not in these files, so they will not be adjusted
for.

## AI Disclosure

I used Grok 4.7 High while working on this proposal.

Edwards, Griffin, Erik Nesson, Joshua J. Robinson, and Fredrick Vars.
2018. “Looking down the Barrel of a Loaded Gun: The Effect of Mandatory
Handgun Purchase Delays on Homicide and Suicide.” *The Economic Journal*
128 (616): 3117–40. <https://doi.org/10.1111/ecoj.12567>.

Luca, Michael, Deepak Malhotra, and Christopher Poliquin. 2017. “Handgun
Waiting Periods Reduce Gun Deaths.” *Proceedings of the National Academy
of Sciences* 114 (46): 12162–65.
<https://doi.org/10.1073/pnas.1619896114>.
