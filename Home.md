# Transactions
A session is
* Open session: start transaction
* Close session: end transaction
* Commit: persist all objects in memory, which are marked as "persisted" and have changed since the last commit and start a new transaction

# Persist vs commit
A **persist** translates a php object into the PDb datamodel and puts it into the persistence map.

A **commit** will check all objects in the persistence map for dirtyness and then write them into the database if necccessary. So the actual persisting takes places with a commit. It is like the commit of a transaction.