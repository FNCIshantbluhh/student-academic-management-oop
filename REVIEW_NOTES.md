# Review Notes

The project demonstrates abstraction, inheritance, encapsulation, polymorphic report display, CSV storage, report generation, and exception handling.

Numeric marks and attendance now reject non-finite values such as NaN. Both values are checked before a new subject or record is changed, so a rejected update cannot leave partial data. Profile changes go through a class method, and duplicate roll numbers in the student CSV are rejected during loading.
