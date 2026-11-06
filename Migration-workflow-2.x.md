## `v1.30.1` --> `v2.0.0`

### Anonymise notification logs (https://github.com/rero/rero-ils/pull/4315)

```python
"""Anonymize the notification logs of already anonymized loans.

To run once in the application context, e.g.: invenio shell < anonymize_notification_logs.py
"""

from itertools import batched

from invenio_search import current_search_client
from invenio_search.engine import dsl

from rero_ils.modules.loans.api import LoansSearch
from rero_ils.modules.operation_logs.api import OperationLog, OperationLogsSearch

ANONYMIZE_SCRIPT = """
ctx._source.loan.patron.name = 'anonymized';
ctx._source.loan.patron.pid = 'anonymized';
ctx._source.notification.recipients = ['anonymized'];
"""

query = (
    OperationLogsSearch()
    .filter("term", record__type="notif")
    .exclude("term", loan__patron__pid="anonymized")
    .source("loan.pid")
)
loan_pids = {hit.loan.pid for hit in query.scan()}
print(f"Loans with non-anonymized notification logs: {len(loan_pids)}")
updated = 0
for chunk in batched(loan_pids, 1000):
    query = LoansSearch().filter("terms", pid=list(chunk)).filter("term", to_anonymize=True).source("pid")
    if anonymized_pids := [hit.pid for hit in query.scan()]:
        response = (
            dsl.UpdateByQuery(using=current_search_client, index=OperationLog.index_name)
            .filter("term", record__type="notif")
            .filter("terms", loan__pid=anonymized_pids)
            .script(source=ANONYMIZE_SCRIPT)
            .params(request_timeout=300)
            .execute()
        )
        updated += response.updated
OperationLogsSearch.flush_and_refresh()
print(f"Anonymized notification logs: {updated}")
```