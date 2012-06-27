# Actions

## Principles:
* Give to platform administrator the ability to modify account properties via automated way (the manual way is to call apis).
* Used by both scheduler for _TimedActions_ and rater in case of _TriggeredActions_.
* Actions are executed in order of timing defined, if more than one action is defined for the same time, weight will sort them. It is perfectly normal to define more than one action on an account.
* ACTION_TAG from user side translates into a block of code inside CGRateS software.
* ACTION_TAG is uniquely defined and hardcoded in CGRateS therefore no misspells in definition on user side are accepted.


## Action Tags:
* **TOPUP**: Add account balance. If the specific balance is not defined, define it (eg: minutes per destination).
* **TOPUP_RESET**: Add account balance. If previous balance found of the same type, reset it before adding.

* **DEBIT**: Debit account balance.

* **SET_POSTPAID**: Sets account to postpaid, maintains it's balances.

* **RESET_POSTPAID**: Set account to postpaid, reset all it's balances.

* **SET_PREPAID**: Sets account to prepaid, maintains it's balances. Makes sense after an account was set to POSTPAID and admin wants it back.

* **RESET_PREPAID**: Set account to prepaid, reset all it's balances.