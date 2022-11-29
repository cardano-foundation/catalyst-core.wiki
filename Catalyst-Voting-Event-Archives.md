👋🏼 Welcome to the Catalyst Voting Event Archives!

Here, you’ll find verifiable voting results from the funds we’ve hosted. You can choose to browse formatted announcement PDFs, explore data tables, or dig into raw archives to take a closer look at results.

PDFs are created and hosted by IOG. Data tables are distributed copies of the data used to construct the results at the end of voting. Raw archives include everything needed to recreate the entire play-by-play of voting and tallying.

Here’s why you might choose each:
 - PDF: learn fund winners and high level voting stats
 - Database: query data to answer a question
 - Archives: e2e audit of vote / tally integrity

Check out the tutorials below the table for more information on using each kind of data source.

- [Voting Event Data](#voting-event-data)
- [Tutorials](#tutorials)
  - [PDF](#pdf)
  - [Database](#database)
  - [Archives](#archives)

## Voting Event Data

| Fund Title | Database | Voting Results |
|---	     |---	             |---    |
| Fund 9  	 | [sqlite](https://ipfs.io/ipfs/bafybeicghnoztrce33okdnhskvlwdnweem3pqsjo7xtkbcopip25qvbliy/catalyst-fund9-vitss-database.sqlite3)| [pdf](https://drive.google.com/file/d/1HiI0fgiJWbirl2QEGNwiUbKLSQXqdxdv/view) |

## Tutorials

### PDF

This is your best starting point for reviewing outcomes in each event. The searchable PDF presents voting data and funding results for every proposal, segmented by challenge. See the PDF cover page for additional details on how to use.

### Database

Want to interrogate the voting results with custom queries to answer a question or visualize in a new way? Download a copy of the data used to construct the results PDF, and go nuts!

To view, any SQLite browser can be used. A popular open-source and free tool that supports most operating systems is [DB Browser for SQLite](https://sqlitebrowser.org/).

### Archives

Follow these detailed instructions to perform an end-to-end audit of a voting event. This guide will help you...
* Set up the right tools on your machine
* Download raw archives of block0, proposal details, and voting transactions
* Use checksum / hash to verify correct versions of all data
* Run Catalyst Toolbox to stitch it all together and recreate the play-by-play