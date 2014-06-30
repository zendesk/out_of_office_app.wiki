Welcome to the out-of-office-app wiki!

1. [Agent] Away button that re-assigns tickets to parent group of current assignee with tag & trigger combinations
2. [Agent] User profile location to mark as OOO
3. [Admin] Bulk edit OOO status for agents
4. [Admin] List of agents & their OOO status
5. [Agent] Prevent tickets from being assigned to agent that is OOO (Save Hook)
6. [Agent] Option to re-assign all pending tickets to parent group when marking as OOO
7. [Agent] Scheduling option to set OOO in the future (See Below 'Workaround:')

Workaround: 
Before save, display a modal that warns ‘you are still listed as on vacation. Please change your out-of-office status to prevent this pop-up in the future’. Then, when they do the ‘I’m Back’ button, the app can remove all of the ooo tags from their pending tickets, ensuring that from that point on their reopens don’t filter back to the queue.