Bugfix release. Changes:
- Reverted some changes to build submission logic in order to prevent invalid tasks
- Packages that cannot be built due to no SRPM are marked as such
- Avoid spurious ORM queries in resolver
- Enabled automatic restarts on failure by systemd 