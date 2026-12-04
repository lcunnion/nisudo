# nisudo
a tool of dubious wisdom for granting non-interactive sudo to non-sudo user accounts.  can be set to hold according to a time duration, or until the user logout.  use case is for granting agentic ai accounts to have temporary sudo to complete tasks without constantly asking for your attention.

# nisudo                    # Grant me 60 minutes
# nisudo 15                 # Grant me 15 minutes
# nisudo alice 30           # Grant alice 30 minutes
# nisudo -u alice 30        # Same, using -u
# nisudo -l                 # Grant me access until this login ends
# nisudo -r -u alice        # Remove alice's grant
# nisudo --status.          # USER    REMAINING
#                             alice   0h 42m 18s
#                             pi      until session ends
