# CRM Tally Integration

A app that integrates CRM functionality with Tally ERP for seamless data synchronization between OneHash CRM and accounting system.

## Features

- **Customer Sync**: Automatic synchronization of customers between OneHash CRM and Tally
- **Real-time Data**: Keep both systems updated with latest information
- **Lead Management**: Enhanced lead tracking with Tally integration
- **Sales Workflow**: Streamlined process from lead to invoice

## Installation

```bash
# Get the app
bench get-app https://github.com/yourusername/crm_tally_integration.git

# Install on site
bench --site your-site-name install-app crm_tally_integration

# Migrate
bench --site your-site-name migrate
```

## Usage

- **Sync Customers**: Automatically sync customer data between systems
- **Lead Conversion**: Convert leads with automatic Tally customer creation
- **Sales Orders**: Create sales entries in Tally from CRM deals
- **Reporting**: View combined CRM and Tally insights

## Requirements

- Frappe Framework v14+
- Tally ERP v9+ with TDL support
- Python 3.8+

## Support

- Issues: [GitHub Issues](https://github.com/yourusername/crm_tally_integration/issues)
- Documentation: Check the docs folder for detailed guides

## License

MIT License