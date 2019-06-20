<pre>
   COMMAND  : The server command name.
   ARGS     : A list of arguments to supply to the command.

COMMANDS: 
    user-exists &lt;username&gt;
        Test to see if a user exists.
        &lt;username&gt; - the username to test.

    get-user-account-balance &lt;username&gt; [&lt;account&gt;]
        Get a user&apos;s current account balance.
        &lt;username&gt; - the user&apos;s username.
        [&lt;account&gt;] - Optional personal account name. Only used when multiple
            personal accounts are enabled. Leave blank to get total balance.

    get-user-property &lt;username&gt; &lt;property&gt;
        Gets a user property.
        &lt;username&gt; - the name of the user.
        &lt;property&gt; - the name of the property to get. Valid properties include:
            balance - the user&apos;s current account balance
            primary-card-number - the user&apos;s primary card number
            secondary-card-number - the user&apos;s secondary card number
            card-pin - the user&apos;s card pin number
            default-shared-account - the user&apos;s default shared account name
            auto-shared-account - the user&apos;s automatically selected shared account
            department - the user&apos;s department
            disabled-net - whether or not the user&apos;s internet access is
                           currently disabled
            disabled-print - whether or not the user&apos;s printing is currently
                             disabled
            email - the user&apos;s email
            full-name - the user&apos;s full name
            notes - notes for the user
            office - the user&apos;s office
            print-stats.job-count - the total print job count for the user
            print-stats.page-count - the total printed page count for the user
            net-stats.data-mb - the internet data used by the user (in MB)
            net-stats.time-hours - the internet time used by the user (in hours)
            restricted - whether or not the user is currently restricted
            account-selection.mode - the user&apos;s current account selection mode
            account-selection.can-charge-personal - whether or not the user     
                                   can charge to their personal account
            account-selection.can-charge-shared-from-list - whether or not the
                      user can charge to a shared account, selected from a list
            account-selection.can-charge-shared-by-pin - whether or not the user
                      can charge to a shared account, selected by PIN
            other-emails - the user&apos;s other emails
            username-alias - the user&apos;s alias. Only used when username aliasing
                          is enabled 
            home - the user&apos;s home folder (a double-quoted UNC path) 
            unauthenticated - whether or not the user is an unauthenticated user
            dont-hold-jobs-in-release-station - whether the user&apos;s job will
                                                bypass release queues
            dont-apply-printer-filter-rules - whether the user&apos;s job will
                                                bypass printer filters
            printer-cost-adjustment-rate-percent - percentage rate to adjust the
                                                   user&apos;s job cost by
            dont-archive - whether the user&apos;s jobs will be archived
            auto-release-jobs - whether the user&apos;s jobs will always release on  
                                device login or not
            overdraft-amount - the user&apos;s individual overdraft amount           

    set-user-property &lt;username&gt; &lt;property&gt; &lt;value&gt;
        Sets a user property.
        &lt;username&gt; - the name of the user.
        &lt;property&gt; - the name of the property to set. Valid properties and
                     values include:
            balance - the user&apos;s current account balance (a decimal number)
            primary-card-number - the user&apos;s card number (any text)
            secondary-card-number - the user&apos;s secondary card number (any text)
            card-pin - the user&apos;s card pin number (any text)
            default-shared-account - the user&apos;s default shared account name
            department - the user&apos;s department (any text)
            disabled-net - whether or not the user&apos;s internet access is
                           currently disabled (TRUE or FALSE)
            disabled-print - whether or not the user&apos;s printing is currently
                             disabled (TRUE or FALSE)
            email - the user&apos;s email (an email address, or any text)
            full-name - the user&apos;s full name (any text)
            notes - notes for the user (any text)
            office - the user&apos;s office (any text)
            password - the user&apos;s password (for internal users only) (any text)
            restricted - whether or not the user is currently restricted
                         (TRUE or FALSE)
            other-emails - the user&apos;s other emails
                           (a comma separated list)
                           Use blank to clear all other emails 
            username-alias - the user&apos;s alias. Only used when username aliasing
                          is enabled 
            home - the user&apos;s home folder (a double-quoted UNC path) 
            unauthenticated - whether or not the user is an unauthenticated user
            dont-hold-jobs-in-release-station - whether the user&apos;s job will
                                                bypass release queues
                                                (TRUE or FALSE)
            dont-apply-printer-filter-rules - whether the user&apos;s job will
                                              bypass printer filters 
                                              (TRUE or FALSE)
            printer-cost-adjustment-rate-percent - percentage rate to adjust the
                                                   user&apos;s job cost by
                                                   (a decimal number)
            dont-archive - whether the user&apos;s jobs will be archived
                           (TRUE or FALSE)
            auto-release-jobs - whether the user&apos;s jobs will always release on
                                device login or not (TRUE or FALSE)
            overdraft-amount - the user&apos;s individual overdraft amount
                               (a decimal number). This value is only relevant
                               if the user account is restricted and the user&apos;s
                               overdraft mode is set to &apos;individual&apos;.
        &lt;value&gt; - the value to set (see &lt;property&gt; for valid values).

    clear-user-advanced-printer-settings &lt;username&gt;
        Clear a user&apos;s override printer/device settings
        &lt;username&gt; - the user&apos;s username

    adjust-user-account-balance &lt;username&gt; &lt;adjustment&gt; &lt;comment&gt; [&lt;account&gt;]
        Adjust a user&apos;s account balance.
        &lt;username&gt; - the user&apos;s username.
        &lt;adjustment&gt; - the adjustment amount as a number. +ve or -ve.
        &lt;comment&gt; - a comment to be associated with the transaction.
        [&lt;account&gt;] - Optional personal account name. Only used when multiple
            personal accounts are enabled.

    adjust-user-account-balance-if-available &lt;username&gt; &lt;adjustment&gt; \
                &lt;comment&gt; [&lt;account&gt;]
        Adjust a user&apos;s account balance if there is enough credit available.
        &lt;username&gt; - the user&apos;s username.
        &lt;adjustment&gt; - the adjustment amount as a number. +ve or -ve.
        &lt;comment&gt; - a comment to be associated with the transaction.
        [&lt;account&gt;] - Optional personal account name. Only used when multiple
            personal accounts are enabled.

    adjust-user-account-balance-if-available-leave-remaining &lt;username&gt; \
                &lt;adjustment&gt; &lt;leave-remaining&gt; &lt;comment&gt; [&lt;account&gt;]
        Adjust a user&apos;s account balance if there is enough credit available
        to leave the given amount available in the account.
        &lt;username&gt; - the user&apos;s username.
        &lt;adjustment&gt; - the adjustment amount as a number. +ve or -ve.
        &lt;leave-remaining&gt; - the amount to leave in the account.
        &lt;comment&gt; - a comment to be associated with the transaction.
        [&lt;account&gt;] - Optional personal account name. Only used when multiple
            personal accounts are enabled.

    adjust-user-account-balance-by-group &lt;group&gt; &lt;adjustment&gt; &lt;comment&gt; \
                [&lt;account&gt;]
        Adjust the account balance for all users in a group.  This process 
        happens in the background.
        &lt;group&gt; - the group for which all users&apos; accounts are to be adjusted.
        &lt;adjustment&gt; - the adjustment amount as a number. +ve or -ve.
        &lt;comment&gt; - a comment to be associated with the transaction.
        [&lt;account&gt;] - Optional personal account name. Only used when multiple
            personal accounts are enabled.

    adjust-user-account-balance-by-group-up-to &lt;group&gt; &lt;adjustment&gt; &lt;limit&gt;
                &lt;comment&gt; [&lt;account&gt;]
        Adjust the account balance for all users in a group, but don&apos;t increase
        user balance beyond the given limit.  This process happens in the
        background.
        &lt;group&gt; - the group for which all users&apos; accounts are to be adjusted.
        &lt;adjustment&gt; - the adjustment amount as a number. Must be +ve
        &lt;limit&gt; - don&apos;t increase user balance beyond this limit.
        &lt;comment&gt; - a comment to be associated with the transaction.
        [&lt;account&gt;] - Optional personal account name. Only used when multiple
            personal accounts are enabled.

    set-user-account-balance &lt;username&gt; &lt;balance&gt; &lt;comment&gt; [&lt;account&gt;]
        Set a user&apos;s account balance to a set value.
        &lt;username&gt; - the user&apos;s username.
        &lt;balance&gt; - set the account to this value. +ve or -ve.
        &lt;comment&gt; - a comment to be associated with the transaction.
        [&lt;account&gt;] - Optional personal account name. Only used when multiple
            personal accounts are enabled.

    set-user-account-balance-by-group &lt;group&gt; &lt;balance&gt; &lt;comment&gt; [&lt;account&gt;]
        Set the balance for each member of a group to the given value.  This 
        process happens in the background. 
        &lt;group&gt; - the group for which all users&apos; balance is to be set.
        &lt;balance&gt; - the value to set all users&apos; balance to. +ve or -ve.
        &lt;comment&gt; - a comment to be associated with the transaction.
        [&lt;account&gt;] - Optional personal account name. Only used when multiple
            personal accounts are enabled.

    reset-user-counts &lt;username&gt; &lt;reset_by&gt;
        Reset the page and job counts associated with a user.
        &lt;username&gt; - the user&apos;s username.
        &lt;reset_by&gt; - name of the user/script/process resetting the counts.

    re-apply-initial-user-settings &lt;username&gt;
        Re-applies initial settings on the user. Initial user settings are based
        on group membership.
        &lt;username&gt; - the user&apos;s username. 

    disable-printing-for-user &lt;username&gt; &lt;minutes_disabled&gt;
        Disable printing for a user for a set period of time.
        &lt;username&gt; - the name of the user to disable printing for.
        &lt;minutes_disabled&gt; - the time in minutes to disable. -1 indicates 
        forever.

    add-new-user &lt;username&gt;
        Trigger the process of adding a new user account. Assuming the user 
        exists in the OS/Network/Domain user directory, the account will be 
        created with the correct initial settings as defined by the rules 
        set up in the admin interface under the Groups section.
        &lt;username&gt; - the user&apos;s system username.

    rename-user &lt;current_username&gt; &lt;new_username&gt;
        Rename the given existing user. Use this method with care. Renaming a
        user should be performed in conjunction with renaming the user in the
        OS/Network/Domain.
        &lt;current_username&gt; - the name of the user to rename.
        &lt;new_username&gt; - the user&apos;s new name.

    export-user-data-history &lt;username&gt; &lt;savelocation&gt; 
      Export user data from the following reports into five CSV files
          User list
          User printing - logs
          Shared account security access
          User environmental impact - summary
          Transaction logs
      &lt;username&gt; - the user&apos;s system username.
      &lt;savelocation&gt; - the storage location for the five CSV files.
      Please note the csv files will be owned by the system account running the 
      PaperCut process, and so &lt;savelocation&gt; must also have write permissions 
      for this user.

    delete-existing-user &lt;username&gt; [&lt;flags&gt;]
        Delete a user account from the system.  Use this method with care. 
        Calling this will permanently delete the user account from the user 
        list (print history records remain).
        &lt;username&gt; - the user&apos;s system username.
        [&lt;flags&gt;] - Available flags include:
          permanently-redact-user-data - permanently redact user data stored 
          in PaperCut. This is not a placeholder and must be used with care. 
          This is a one-way operation that cannot be undone.
          The Application Log displays the redact event associated with the user
          Data identifying the user is redacted in the following sections: 
            User Details
            Job Logs
            Reports.
          Data identifying the user is not shown in the following sections: 
            Audit Log
            Environmental dashboard
          The following user-identifying data elements are unaffected: 
            Email addresses in other sections of PaperCut excluding User Details
            Archived print jobs in Job Log of the redacted user
            Previous events associated with the redacted user in Application Log

    add-new-internal-user &lt;username&gt; &lt;password&gt; &lt;full_name&gt; &lt;email&gt; &lt;card-id&gt;
                          &lt;pin&gt;
        Create a new internal user.  Username and password are required.  Other
        properties may be omitted.  Properties may be changed after creation
        using &apos;set-user-property&apos;.  For more information about internal users
        See the user manual chapter &apos;Internal Users&apos;.
        &lt;username&gt; - (required) the username of the new internal user.
        &lt;password&gt; - (required) user&apos;s password.
        &lt;full_name&gt; - (optional) user&apos;s full name.
        &lt;email&gt; - (optional) user&apos;s email address.
        &lt;card-id&gt; - the user&apos;s card or identity number.
        &lt;pin&gt; - the user&apos;s card/id PIN.

    look-up-user-name-by-id-no &lt;id-no&gt;
        Looks up the user with the given user id number and prints out their
        user name.  If no match was found an empty line is printed out.
        &lt;id-no&gt; - The user id number to look up.

    look-up-user-name-by-card-no &lt;card-no&gt;
        Looks up the user with the given user card number and prints out their
        user name.  If no match was found an empty line is printed out.
        &lt;card-no&gt; - The user card number to look up.

    add-user-to-group &lt;username&gt; &lt;group&gt;
          Add a user to the specified group. It changes the group 
          membership within the application not in the OS/Network/Domain user
          directory.
        &lt;username&gt; - the name of the user.
        &lt;group&gt; - the name of the group to which the user needs to be added.

    remove-user-from-group &lt;username&gt; &lt;group&gt;
          Remove a user from the specified group. It changes the group 
          membership within the application not in the OS/Network/Domain user
          directory.
        &lt;username&gt; - the name of the user.
        &lt;group&gt; - the name of the group from which the user needs to be removed.

    add-admin-access-user &lt;username&gt;
        Add a user as an admin with default admin rights.
        &lt;username&gt; - the name of the user.

    remove-admin-access-user &lt;username&gt;
        Remove an admin user from the list of admins.
        &lt;username&gt; - the name of the user.

    add-admin-access-group &lt;groupname&gt;
        Add a group as an admin group with default admin rights.
        &lt;groupname&gt; - the name of the group.

    remove-admin-access-group &lt;groupname&gt;
        Remove a group from the list of admin groups.
        &lt;groupname&gt; - the name of the group.

    set-user-account-selection-auto-select-shared-account &lt;username&gt;
                                                          &lt;account_name&gt;
                                                          &lt;charge_personal&gt;
        Sets a user&apos;s account selection to charge to a single shared account.
        &lt;username&gt; - the name of the user.
        &lt;account_name&gt; - Full name of the shared account to charge to.
        &lt;charge_personal&gt; - whether or not personal account should be charged.
                            (TRUE or FALSE)

    set-user-account-selection-auto-charge-personal &lt;username&gt; [&lt;withPopup&gt;]
        Sets a user&apos;s account selection to automatically charge to their 
        personal account.
        &lt;username&gt; - the name of the user.
       [&lt;withPopup&gt;] - (optional) whether or not a confirmation popup is     
                       displayed. (TRUE or FALSE). Default FALSE.

    set-user-account-selection-standard-popup &lt;username&gt; &lt;allow_personal&gt;
                                              &lt;allow_list_selection&gt;
                                              &lt;allow_pin_code&gt;
                                              &lt;allow_printing_as_another_user&gt;
                                              &lt;charge_to_personal&gt;
                                              [&lt;default_shared_account&gt;]
        Sets a user&apos;s account selection to standard account selection popup.
        &lt;username&gt; - the name of the user.
        &lt;allow_personal&gt; - allow user to charge to personal account.
        &lt;allow_list_selection&gt; - allow user to select a shared account from
                                 list. (TRUE  or FALSE)
        &lt;allow_pin_code&gt; - allow user to select a shared account using pin.
        &lt;allow_printing_as_another_user&gt; - allow user to print as another user.
        &lt;charge_to_personal&gt; - when shared account is selected charge to
                               personal account. (TRUE or FALSE)
        [&lt;default_shared_account&gt;] - Optional default shared account

    list-user-accounts
        List the names of all the user accounts in the system, sorted by
        username, one per line.

    get-total-users
        Gets a count of all the users in the system.

    list-shared-accounts
        List the names of all the shared accounts in the system, sorted by
        shared account name, one per line.

    list-user-shared-accounts &lt;username&gt; [&lt;ignoreAccountMode&gt;]
        List the names of all the shared accounts accessible by the given user
        sorted by account name, one per line.
        &lt;username&gt; - User for which to list accounts
        [&lt;ignoreAccountMode&gt;] - Optional. Specify TRUE to ignore user&apos;s
                                account selection mode. (TRUE or FALSE)

    shared-account-exists &lt;account_name&gt;
        Test to see if a shared account exists.
        &lt;account_name&gt; - the shared account name to test.

    get-shared-account-account-balance &lt;account_name&gt;
        Get shared account&apos;s current account balance.
        &lt;account_name&gt; - the shared account&apos;s full name.

    get-shared-account-property &lt;account_name&gt; &lt;property&gt;
        Gets a shared account property.
        &lt;account_name&gt; - the name of the shared account.
        &lt;property&gt; - the name of the property to get. Valid properties include:
            access-groups - the shared account&apos;s access groups
                            (a comma separated list)
                            Use blank to clear all groups
            access-users - the shared account&apos;s access users
                           (a comma separated list)
                            Use blank to clear all users
            account-id - the shared account&apos;s unique identifier
            balance - the shared account&apos;s current balance
            comment-option - the shared account&apos;s commenting option
            disabled - whether or not the shared account is currently disabled
            invoice-option - the shared account&apos;s invoicing option
            notes - notes for the shared account
            overdraft-amount - the shared account&apos;s individual overdraft 
                                balance
            pin - the shared account&apos;s PIN
            restricted - whether or not the shared account is currently
                         restricted

    set-shared-account-property &lt;account_name&gt; &lt;property&gt; &lt;value&gt;
        Sets a shared account property.
        &lt;account_name&gt; - the name of the shared account.
        &lt;property&gt; - the name of the property to set. Valid properties and
                     values include:
            access-groups - the shared account&apos;s access groups)
                            (a comma separated list)
            access-users - the shared account&apos;s access users
                           (a comma separated list)
            balance - the shared account&apos;s current balance (a decimal number)
            comment-option - the shared account&apos;s commenting option. One of:
                NO_COMMENT - no comment may be entered
                COMMENT_REQUIRED - a comment must be entered
                COMMENT_OPTIONAL - the user may enter a comment or not
            disabled - whether or not the shared account is currently disabled
                       (TRUE or FALSE)
            invoice-option - the shared account&apos;s invoicing option. One of:
                ALWAYS_INVOICE - print jobs will always be invoiced
                NEVER_INVOICE - print jobs will never be invoiced
                USER_CHOICE_ON - the user can choose (default on/yes)
                USER_CHOICE_OFF - the user can choose (default off/no)
            notes - notes for the shared account (any text)
            pin - the shared account&apos;s PIN (any text, must be unique)
            restricted - whether or not the shared account is currently
                         restricted (TRUE or FALSE)
            overdraft-amount - the shared accounts&apos;s individual overdraft 
                                amount (a decimal number). This value is only 
                                relevant if the shared account is restricted and
                                the shared account&apos;s overdraft mode is set to
                                &apos;individual&apos;.
        &lt;value&gt; - the value to set (see &lt;property&gt; for valid values).

    adjust-shared-account-account-balance &lt;account_name&gt; &lt;adjustment&gt; &lt;comment&gt;
        Adjust a shared account&apos;s account balance.
        &lt;account_name&gt; - the shared account&apos;s full name.
        &lt;adjustment&gt; - the adjustment amount as a number. +ve or -ve.
        &lt;comment&gt; - a comment to be associated with the transaction.

    set-shared-account-account-balance &lt;account_name&gt; &lt;balance&gt; &lt;comment&gt;
        Set a shared account&apos;s balance to a set value.
        &lt;account_name&gt; - the shared account&apos;s full name.
        &lt;balance&gt; - set the account to this value. +ve or -ve.
        &lt;comment&gt; - a comment to be associated with the transaction.

    add-new-shared-account &lt;shared_account_name&gt;
        Add a new shared account.
        &lt;shared_account_name&gt; - the name of the shared account.

    rename-shared-account &lt;curr_shared_account_name&gt; &lt;new_shared_account_name&gt;
        Rename an existing shared account.
        &lt;curr_shared_account_name&gt; - Current shared account name. Use a &apos;\&apos; to
                                     denote a subaccount e.g.: &apos;parent\sub&apos;
        &lt;new_shared_account_name&gt; - New shared account name.
    delete-existing-shared-account &lt;shared_account_name&gt;
        Delete a shared account from the system.  Use this method with care.
        Calling this will permanently delete it from the shared account list
        (print history records will remain).
        &lt;shared_account_name&gt; - the name of the shared account to delete.

    add-shared-account-access-user &lt;shared_account_name&gt; &lt;username&gt;
        Allow the given user access to the given shared account without using
        a pin.
        &lt;shared_account_name&gt; - the name of the shared account to allow access
                                to.
        &lt;username&gt; - the name of the user to give access to.

    add-shared-account-access-group &lt;shared_account_name&gt; &lt;group_name&gt;
        Allow the given group access to the given shared account without using
        a pin.
        &lt;shared_account_name&gt; - the name of the shared account to allow access
                                to.
        &lt;group_name&gt; - the name of the group to give access to.

    remove-shared-account-access-user &lt;shared_account_name&gt; &lt;username&gt;
        Revoke the given user&apos;- access to the given shared account.
        &lt;shared_account_name&gt; - the name of the shared account to revoke access
                                to.
        &lt;username&gt; - the name of the user to revoke access for.

    remove-shared-account-access-group &lt;shared_account_name&gt; &lt;group_name&gt;
        Revoke the given group&apos;s access to the given shared account.
        &lt;shared_account_name&gt; - the name of the shared account to revoke access
                                to.
        &lt;group_name&gt; - the name of the group to revoke access for.

    get-printer-property &lt;server_name&gt; &lt;printer_name&gt; &lt;property&gt;
        Gets a printer property.
        &lt;server_name&gt; - the name of the server the printer is hosted on.
        &lt;printer_name&gt; - the name of the printer.
        &lt;property&gt; - the name of the property to get. Valid properties include:
            cost-model - the cost model used by the printer (e.g. SIMPLE)
            custom-field-1 - the value for custom field 1 if set.
            custom-field-2 - the value for custom field 2 if set.
            custom-field-3 - the value for custom field 3 if set.
            custom-field-4 - the value for custom field 4 if set.
            custom-field-5 - the value for custom field 5 if set.
            custom-field-6 - the value for custom field 6 if set.
            disabled - whether or not the printer is currently disabled
            print-stats.job-count - the total print job count for this printer
            print-stats.page-count - the total printed page count for this
                                     printer
            printer-id - the printer&apos;s unique identifier

    set-printer-property &lt;server_name&gt; &lt;printer_name&gt; &lt;property&gt; &lt;value&gt;
        Sets a printer property.
        &lt;server_name&gt; - the name of the server the printer is hosted on.
        &lt;printer_name&gt; - the name of the printer.
        &lt;property&gt; - the name of the property to set. Valid properties and
                     values include:
            disabled - whether or not the printer is currently disabled
                       (TRUE or FALSE)
            custom-field-1 - the value for custom field 1
            custom-field-2 - the value for custom field 2
            custom-field-3 - the value for custom field 3
            custom-field-4 - the value for custom field 4
            custom-field-5 - the value for custom field 5
            custom-field-6 - the value for custom field 6
            override-user-level-settings - whether or not printer should
                                           override user level settings.
                                           (TRUE or FALSE)
            override-user-level-settings-charge-to - the name of the shared 
                                    account. Use &quot;[personal]&quot; for personal
                                    account. Use blank to disable charge to
                                    settings.
        &lt;value&gt; - the value to set (see &lt;property&gt; for valid values).

    list-printers
        List the names of all the printers in the system, sorted by
        printer name, one per line.

    set-printer-cost-simple &lt;server_name&gt; &lt;printer_name&gt; &lt;cost_per_page&gt;
        Sets the printer&apos;s page cost (using SIMPLE charging model).
        &lt;server_name&gt; - the name of the server the printer is hosted on.
        &lt;printer_name&gt; - the name of the printer.
        &lt;cost_per_page&gt; - the cost per page (simple charging model)

    get-printer-cost-simple &lt;server_name&gt; &lt;printer_name&gt;
        Get the printer&apos;s page cost (using SIMPLE charging model).
        &lt;server_name&gt; - the name of the server the printer is hosted on.
        &lt;printer_name&gt; - the name of the printer.

    reset-printer-counts &lt;server_name&gt; &lt;printer_name&gt; &lt;reset_by&gt;
        Reset the page and job counts associated with a printer.
        &lt;server_name&gt; - the name of the server hosting the printer.
        &lt;printer_name&gt; - the printer&apos;s name.
        &lt;reset_by&gt; - name of the user/script/process resetting the counts.

    add-printer-group &lt;server_name&gt; &lt;printer_name&gt; &lt;printer_group_name&gt;
        Add a printer to a single printer group in addition to existing printer
        group membership.
        &lt;server_name&gt; - the name of the server hosting the printer.
        &lt;printer_name&gt; - the printer&apos;s name.
        &lt;printer_group_name&gt; -  name of a printer group.

    set-printer-groups &lt;server_name&gt; &lt;printer_name&gt; &lt;printer_group_names&gt;
        Set the printer groups a printer belongs to, overwriting any existing
        group membership.
        &lt;server_name&gt; - the name of the server hosting the printer.
        &lt;printer_name&gt; - the printer&apos;s name.
        &lt;printer_group_names&gt; - a comma separated list of printer group names.
                                To clear all group association set to &quot;&quot;.

    enable-printer &lt;server_name&gt; &lt;printer_name&gt;
        Disable a printer for a set period of time.
        &lt;server_name&gt; - the name of the server hosting the printer.
        &lt;printer_name&gt; - the printer&apos;s name.

    disable-printer &lt;server_name&gt; &lt;printer_name&gt; &lt;minutes_disabled&gt;
        Disable a printer for a set period of time.
        &lt;server_name&gt; - the name of the server hosting the printer.
        &lt;printer_name&gt; - the printer&apos;s name.
        &lt;minutes_disabled&gt; - the time in minutes to disable. -1 indicates 
        forever.

    delete-printer &lt;server_name&gt; &lt;printer_name&gt;
        Delete a printer.
        &lt;server_name&gt; - the name of the server hosting the printer.
        &lt;printer_name&gt; - the printer&apos;s name. Use &quot;[All Printers]&quot; to delete
                         all printers on the specified server.

    rename-printer &lt;server_name&gt; &lt;printer_name&gt; &lt;new_server_name&gt;
                   &lt;new_printer_name&gt;
        Rename a printer. This can be useful after migrating a print queue or
        print server (i.e. the printer retains its history and settings under
        the new name). Note that in some cases case sensitivity is important, so
        care should be taken to enter the name exactly as it appears in the OS.
        &lt;server_name&gt; - the existing printer&apos;s server name
        &lt;printer_name&gt; - the existing printer&apos;s queue name
        &lt;new_server_name&gt; - the new printer&apos;s server name
        &lt;new_printer_name&gt; - the new printer&apos;s queue name

    add-printer-access-group &lt;server_name&gt; &lt;printer_name&gt; &lt;group_name&gt;
        Adds the user group to the printer&apos;s access group list.
        &lt;server_name&gt; - the printer&apos;s server name
        &lt;printer_name&gt; - the printer&apos;s queue name
        &lt;group_name&gt; - the name of the user group that needs to be added.

    remove-printer-access-group &lt;server_name&gt; &lt;printer_name&gt; &lt;group_name&gt;
        Removes the user group from the printer&apos;s access group list.
        &lt;server_name&gt; - the printer&apos;s server name
        &lt;printer_name&gt; - the printer&apos;s queue name
        &lt;group_name&gt; - the name of the user group that needs to be removed.

    enable-printer-snmpv3 &lt;server_name&gt; &lt;printer_name&gt; 
                          &lt;context_name&gt; &lt;user_name&gt; 
                          &lt;auth_password&gt; &lt;privacy_password&gt; 
                          &lt;auth_protocol&gt; &lt;privacy_protocol&gt; 
        Enables SNMP V3 for the printer for printer status and Toner information
        &lt;server_name&gt; - the printer&apos;s server name
        &lt;printer_name&gt; - the printer&apos;s queue name.
                         Use &quot;[All Printers]&quot; to enable
                         all printers on the specified server.
                         NB: This makes sense if all printers are from the same vendor.
        &lt;context_name&gt; - the SNMP v3 context name
        &lt;user_name&gt; - the SNMP v3 authentication user name
        &lt;auth_password&gt; - the SNMP v3 authentication password
        &lt;auth_protocol&gt; - the SNMP v3 authentication protocol
        &lt;privacy_protocol&gt; - the SNMP v3 privacy/encryption protocol.

    disable-printer-snmpv3 &lt;server_name&gt; &lt;printer_name&gt; 
        Disables SNMP V3 for the printer for printer status and Toner information
        Any SNMP requests will revert to SNMP V1
        &lt;server_name&gt; - the printer&apos;s server name
        &lt;printer_name&gt; - the printer&apos;s queue name.
                         Use &quot;[All Printers]&quot; to disable SNMP V3
                         on all printers on the specified server.

    get-printer-snmpv3 &lt;server_name&gt; &lt;printer_name&gt; 
        Get SNMP V3 printer configuration settings 
        &lt;server_name&gt; - the printer&apos;s server name
        &lt;printer_name&gt; - the printer&apos;s queue name.
                         Use &quot;[All Printers]&quot; to get SNMP V3 info
                         on all printers on the specified server.

    enable-device-snmpv3 &lt;device_name&gt; 
                          &lt;context_name&gt; &lt;user_name&gt; 
                          &lt;auth_password&gt; &lt;privacy_password&gt; 
                          &lt;auth_protocol&gt; &lt;privacy_protocol&gt; 
        Enables SNMP V3 for the device for blocking errors or configuration
        &lt;device_name&gt; - the device name
                        Use &quot;[All Devices]&quot; to enable SNMP V3 on all devices.
                        NB: This makes sense if all devices are from the same vendor.
        &lt;context_name&gt; - the SNMP v3 context name
        &lt;user_name&gt; - the SNMP v3 authentication user name
        &lt;auth_password&gt; - the SNMP v3 authentication password
        &lt;auth_protocol&gt; - the SNMP v3 authentication protocol
        &lt;privacy_protocol&gt; - the SNMP v3 privacy/encryption protocol.

    disable-device-snmpv3 &lt;device_name&gt; 
        Disables SNMP V3 for the device for blocking errors or configuration
        Any SNMP requests will revert to SNMP V1 or V2 as appropriate
        &lt;device_name&gt; - the device name.
                        Use &quot;[All Devices]&quot; to disable SNMP V3 on all devices.

    get-device-snmpv3 &lt;device_name&gt; 
        Get SNMP V3 device configuration settings 
        &lt;device_name&gt; - the device name.
                        Use &quot;[All Devices]&quot; to get SNMP V3 info on all devices.

    add-new-group &lt;group_name&gt;
        Add a new group to the system&apos;s group list. If PaperCut is connected
        to a directory server then the group should already exist in the
        network directory.
        &lt;group_name&gt; - The name of the group to add.

    sync-group &lt;group_name&gt;
        Syncs an existing group with the configured directory server, updating
        the group membership
        &lt;group_name&gt; - The name of the group to sync.

    remove-group &lt;group_name&gt;
        Removes the group.
        &lt;group_name&gt; - The name of the group to remove.

    get-user-groups &lt;user_name&gt;
        Retrieves all groups a single user belongs to
        &lt;user_name&gt; - The name of the user to query.

    list-user-groups
        List the names of all the user groups in the system, sorted by
        groupname, one per line.

    group-exists &lt;group_name&gt;
        Test to see if a group exists.
        &lt;group_name&gt; - the group name to test.

    set-group-quota &lt;group_name&gt; &lt;quota_amount&gt; &lt;period&gt; &lt;quota_max_accum&gt;
        &lt;group_name&gt; - the name of the group to set.
        &lt;quota_amount&gt; - the quota amount.
        &lt;period&gt; - the schedule period (i.e. DAILY, WEEKLY, MONTHLY).
        &lt;quota_max_accum&gt; - the quota maximum accumulation amount. Set to 
                            0.0 to have no limit.

    get-group-quota &lt;group_name&gt;
        Get the group quota allocation settings on a given group.
        Returns the quota amount, the schedule period and
             the quota maximumn accumulation amount.
        &lt;group_name&gt; - the name of the group to get.

    use-card &lt;user_name&gt; &lt;card_number&gt;
        Redeem a card and place the credit on the user&apos;s account.
        &lt;user_name&gt; - the name of the user with the account to credit.
        &lt;card_number&gt; - the number of the card to use.

    perform-online-backup
        Start an online backup.  The back file is written to 
        ~/server/data/backups. as a dated, zipped XML file. This process 
        happens in the background.

    perform-group-sync
        Start the process of synchronizing the system&apos;s group membership with
        the OS/Network/Domain&apos;s group membership. A call to this method will
        commence the sync process and the operation will complete in the
        background.

    perform-user-and-group-sync
        Start a full user and group synchronization. This is equivalent to
        pressing the &quot;Synchronize Now&quot; button in the admin interface. No
        existing users will be removed. Whether or not full details for existing
        users will be updated depends on the current user/group sync settings as
        defined in the admin interface. A call to this method will commence the
        sync process and the operation will complete in the background.

    perform-user-and-group-sync-advanced &lt;delete_old_users&gt; &lt;update_details&gt;
        An advanced version of the user and group synchronization process
        providing control over the sync settings. A call to this method will
        commence the sync process and the operation will complete in the
        background.
        &lt;delete_old_users&gt; - set to TRUE remove old users, else FALSE.
        &lt;update_details&gt; - set to TRUE if existing users details (e.g. email,
                           full-name, etc. ) are to be updated.

    add-new-users
        Calling this method will start a specialized user and group  
        synchronization process optimized for tracking down adding any new 
        users that exist in the OS/Network/Domain user directory and not in 
        the system. Any existing user accounts will not be modified. A group 
        synchronization will only be performed if new users are actually added 
        to the system.

    is-task-complete
        Returns TRUE if a long running task such as perform-group-sync,
        perform-user-and-group-sync, or add-new-users has completed.

    get-task-status
        Returns status information such as progress, completion status and, 
        error messages, on the current or last run long running task such as 
        perform-group-sync, perform-user-and-group-sync, or add-new-users.

    batch-import-shared-accounts &lt;import_file&gt; &lt;test&gt;
                                 &lt;delete_non_existent_accounts&gt;
        Import the shared accounts contained in the given tab-delimited import
        file.
        &lt;import_file&gt; - the import file location.
        &lt;test&gt; - (TRUE or FALSE) If TRUE, perform a test only. The printed
                 statistics will show what would have occurred if testing
                 wasn&apos;t enabled. No accounts will be modified.
        &lt;delete_non_existent_accounts&gt; - (TRUE or FALSE) If TRUE, accounts that
                             do not exist in the import file but exist in the
                             system will be deleted.  If FALSE, they will be
                             ignored.

    batch-import-users &lt;import_file&gt; &lt;create_new_users&gt;
        Import the users contained in the given tab-delimited import
        file.  See the user manual chapter &apos;Batch User Data Import and Update&apos;
        for a description of the file format.
        &lt;import_file&gt; - the import file location.
        &lt;create_new_users&gt;
              If TRUE, users only existing in the import file will be newly
              created, otherwise ignored.

    batch-import-internal-users &lt;import_file&gt; &lt;overwrite_existing_passwords&gt;
                                &lt;overwrite_existing_pins&gt;
        Import the internal users contained in the given tab-delimited import
        file.  See the user manual chapter section &apos;Batch Internal User Import
        File Format&apos; for a description of the file format.
        &lt;import_file&gt; - the import file location.
        &lt;overwrite_existing_passwords&gt; (optional, default TRUE) - (TRUE or
              FALSE) If TRUE, passwords from the import file will overwrite
              existing passwords where a user already has a has a password set.
              If FALSE, existing passwords will not be changed.
        &lt;overwrite_existing_pins&gt; (optional, default TRUE) - (TRUE or FALSE) If
              TRUE, PINs from the import file will overwrite existing PINs where
              a user already has a has a PIN set.  If FALSE, existing PINs will
              not be changed.

    batch-import-user-card-id-numbers &lt;import_file&gt; &lt;overwrite_existing_pins&gt;
        Import the user card/ID numbers and PINs contained in the given
        tab-delimited import file.  See the user manual chapter &apos;Advanced User
        Management&apos; for a description of the file format).
        &lt;import_file&gt; - the import file location.
        &lt;overwrite_existing_pins&gt; (optional, default TRUE) - (TRUE or FALSE) If
              TRUE, PINs from the import file will overwrite existing PINs where
              a user already has a has a PIN set.  If FALSE, existing PINs will
              not be changed.

    create-user-client-accounts-file
        Saves a file containing shared accounts data for the user client.
        See the manual for more information on how this feature can be used.
        The file will be saved on the server to the location:
            [app-path]\server\data\client\client-accounts.dat

        If this file already exists it will be over-written.

    get-config &lt;config-name&gt;
        Gets the value of the given config value printing the result.
        If the config value does not exist, a blank string is displayed.
        &lt;config-name&gt; - the name of the config value to get.

    set-config &lt;config-name&gt; &lt;config-value&gt;
        Sets the value of the give config item.
        NOTE: Take care updating config values. You may cause serious
              problems which can only be fixed by reinstallation of
              the application. Use the set-config command at your own risk.
        &lt;config-name&gt; - the name of the config value to set.
        &lt;config-value&gt; - the value to set.

    process-job &lt;job-details&gt;
        Takes the details of a job and logs and charges as if it were a &quot;real&quot;
        job.  Jobs processed via this method are not susceptible to filters,
        pop-ups, hold/release queues etc., they are simply logged.  See the user
        manual section &quot;Importing Job Details&quot; for more information and the
        format of &lt;job-details&gt;.
        &lt;job-details&gt; - the details of the job to log.

    get-user-overdraft-mode &lt;username&gt;
        Gets the overdraft mode for the user (&apos;default&apos; or &apos;individual&apos;).

    set-user-overdraft-mode &lt;username&gt; &lt;overdraft-mode&gt;
        Sets the overdraft mode for the user where &lt;overdraft-mode&gt; is: 
          individual - to use individual overdraft
          default - to use default overdraft

    get-shared-account-overdraft-mode &lt;account_name&gt;
        Gets the overdraft mode for the shared account 
        (&apos;default&apos; or &apos;individual&apos;).

    set-shared-account-overdraft-mode &lt;account_name&gt; &lt;overdraft-mode&gt;
        Sets the overdraft mode for the shared account where &lt;overdraft-mode&gt; 
        is:
          individual - to use individual overdraft
          default - to use default overdraft

    generate-printer-qr-codes &lt;https_on&gt; &lt;server&gt; &lt;port&gt; &lt;dir&gt;
        Generates a QR code for each printer and saves them in &lt;dir&gt;.
        These QR codes can be used from the Mobile Print Release app to release
        a job without the need to log in to a device.
        &lt;https_on&gt; Indicates whether encoded URLs should use HTTP or HTTPS
                   (either TRUE or FALSE)
        &lt;server&gt; public IP address or hostname of the PaperCut MF/NG
                 Application Server
        &lt;port&gt; Port number used by PaperCut MF/NG application server,
               usually 9191 (HTTP) or 9192 (HTTPS)
        &lt;dir&gt; The absolute or relative path from the NG/MF install directory,
              to the folder in which the generated QR codes are
</pre>