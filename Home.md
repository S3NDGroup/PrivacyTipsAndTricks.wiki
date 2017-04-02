Please add Bitcoin transaction creation and formatting tips and tricks here!

* Keep the number of significant bits of change value the same as the significant bits of payment values
* Timelock-transaction-to-current-height + 1
* When picking UTXO, prefer UTXO that are already related to the ones currently selected (i.e. sent to same address)
* If the change amount is less than dust limits + fees it would cost to spend the change amount, avoid change amount and send as fees to miners?
* Try to set the change amount least significant digits to zero to make it less obvious to detect as change