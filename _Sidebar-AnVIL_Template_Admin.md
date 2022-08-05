# Syncing Files

## OTTR ➡️ AnVIL_Template

OTTR changes are pushed to this repositort (AnVIL_Template) via PR. These changes should be checked and merged into `main` prior to doing any syncs to downstream AnVIL repos.

## AnVIL Template ➡️ Downstream Repositories

_Testing your Sync_

You can test the downstream sync by manually running the [Test Sync Files](https://github.com/jhudsl/AnVIL_Template/actions/workflows/test-send-updates.yml) workflow. Select the branch with your changes and select the repository you want to test any new sync-able changes on.

_Syncing_

You can run the sync by manually running the [Sync Files](https://github.com/jhudsl/AnVIL_Template/actions/workflows/send-updates.yml) workflow. Running the sync from main ensures you aren't pushing any incomplete/untested changes downstream.