# Custom Admin Commands
This page documents every custom admin command. These commands can be run with `python manage.py <command>`.

New commands can be created by adding files to `main/management/commands`. See [this](https://docs.djangoproject.com/en/4.2/howto/custom-management-commands/) documentation from Django.

## `reset_online_users`
This command sets all Users to be offline. This can be used if the server was shut off or restarted when people were online, making the online user counts accurate again. Otherwise, there is no need to use this command. The states will automatically be fixed when that user logs in again.