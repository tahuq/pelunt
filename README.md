# pelunt

Clock page CLK2612221955C, published 2026-12-22 19:55 UTC.

pelunt helps volunteers who run community seed libraries catalog donated packets, check germination records, and decide which varieties are due for a fresh trial. It turns a loose box of envelopes into a searchable index that a library can share at a swap table without losing track of where each seed came from.

## What a seed library needs

Seed libraries depend on trust more than on anything else. A member who borrows a packet expects it to be labeled accurately, to be viable, and to come with a note about how it performed last season. Most libraries start with handwritten cards and gradually lose the thread as volunteers rotate. pelunt keeps the cards and adds the structure a large collection needs, without asking volunteers to learn a database.

## Records

Each packet is one record. The fields are the common name, the variety name, the donor, the year of harvest, the quantity in grams, the germination test date, and the germination percentage from the most recent test. A free text field holds growing notes, which can be as long as a paragraph. Records are stored in a folder of small text files, one per variety, so a volunteer can open any record in an ordinary editor.

## Germination tests

The test command takes a variety name and a count of seeds sprouted out of a tray of ten or twenty. pelunt computes the percentage, stores the date, and flags any variety whose most recent test is older than the library's threshold. The default threshold is three years for most crops and two years for onions and parsnips, which lose vigor quickly.

Volunteers often ask whether a single test is enough. The honest answer is that one tray gives a rough estimate, and pelunt reports the sample size next to every percentage so readers can judge it. A result from a tray of ten should not be read with the same confidence as one from a tray of fifty.

## Indexing and search

The index command rebuilds a single summary page that lists every variety, its donor, its last test, and its quantity. The search command accepts words from any field, so typing squash donor lane returns every squash record that mentions that donor in its notes. The summary page is written as plain text and can be printed on a single sheet for the swap table.

## Swaps and lending

pelunt includes a lending log. Each time a packet leaves the library, the borrower's first name and the return date are recorded. When the packet comes back, the return command adds the new quantity and clears the loan. Libraries that prefer not to track names can set the anonymous flag, which stores only a loan count.

## Limits

pelunt does not check seeds for disease or genetic purity. It does not know which varieties cross with which, and it does not offer planting calendars for particular regions. Those questions belong to the library's own growers. The tool only keeps the records that let growers answer them.

## Migration

If your library currently uses a spreadsheet, the import command reads a comma separated file with a header row. Columns that do not match a known field are kept in the notes so that nothing is lost during the move. Run the import on a copy first, and compare the index it prints with the original sheet before retiring the old file.

## Backup

Because records are plain text, any backup tool will do. Copy the folder to a second drive every month, and keep one copy off site. The index is generated and can be rebuilt at any time, so it does not need to be backed up separately.

## Contributing

Volunteers who write code for pelunt should keep the record format stable and documented. Changes to the germination logic need examples from a real library, preferably with the test trays described in words. Pull requests that add new fields must explain how older records will look when read by the new code.
