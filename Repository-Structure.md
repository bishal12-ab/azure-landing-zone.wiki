azure-landing-zone/
├── hub-vnet/
│ ├── main.tf
│ ├── variables.tf
│ └── provider.tf
├── spoke-vnet/
│ ├── modules/
│ │ ├── vnet/
│ │ ├── subnet/
│ │ ├── nic/
│ │ └── vm/
│ └── environments/
│ ├── dev-spoke-vnet/
│ └── prod-spoke-vnet/
├── pipelines/
│ └── github-actions.yaml
└── README.md