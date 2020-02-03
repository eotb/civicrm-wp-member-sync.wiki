# Purpose

The purpose of this fork is to add a default role option.

## How it works
The default role is applied to any membership with a status that doesn't match either the current or expired rules.

## Rule application logic
The rules are applied differently than the original plugin in the following ways.

* When applying the current rule, in addition to removing the expired role, it will also remove the default role if it is different than the current role
* In the original code, the expired role was applied to any status that didn't match the current rule. The new code applies the expired role only to matching statuses. If no default role is defined, it returns to the original logic, applying the expired role to any non-current statuses
* If the membership status does not match the current or expired rules, the current and expired roles are removed and the default role is applied

## Settings page
On the settings page, a field was added allowing the administrator to set the default role to be applied.

## Add and Edit role pages
The javascript logic was modified to allow users to uncheck current statuses without checking expired statuses (and vice versa) if a default role is configured. It will continue, however, to ensure that the same status is not checked in both current and expired.