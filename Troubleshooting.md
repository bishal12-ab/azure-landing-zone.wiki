# 🛠 Troubleshooting

| Issue | Solution |
|------|----------|
| `Error acquiring state lock` | Run `terraform force-unlock <LOCK_ID>` |
| `Authentication failed` | Check `AZURE_CREDENTIALS` secret in GitHub |
| `Insufficient permissions` | Verify Service Principal has `Contributor` role |
| Pipeline stuck at plan | Check backend state file lock in Azure Storage |
