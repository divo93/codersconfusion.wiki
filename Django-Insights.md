### 1. Django querysets use **LEFT OUTER JOIN** by default.
2. To find an equivalent sql query of a django queryset
* * queryset = Model.objects.all()
* * querset.query__str__()