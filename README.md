# Order Flow Performance Testing

A JMeter performance testing suite for testing the complete order flow in a restaurant/food service application.

## Overview

This test plan simulates a complete user journey from login to order creation, including:
- User authentication
- Branch manager login
- Menu retrieval
- Category and item browsing
- Order creation with modifiers

## Prerequisites

- Apache JMeter 5.6.3 or higher
- Java 8 or higher
- Access to the target API environment

## Test Plan Structure

The test includes the following steps:

1. **Login** - User authentication (`/v1/api/user/signin`)
2. **Login by Code** - Branch manager authentication (`/v1/api/user/loginByCode`)
3. **Get Menus** - Retrieve available menus (`/v1/api/menu/getMenus`)
4. **Get Categories** - Fetch menu categories (`/v1/api/category/getCategories`)
5. **Get Menu Items** - List items in a category (`/v1/api/menuItem/getMenuItems`)
6. **Get Item by ID** - Retrieve detailed item information (`/v1/api/menuItem/getMenuItemById`)
7. **Create Order** - Submit an order with selected items (`/v1/api/order/createOrder`)

## Configuration

### Environment Variables

Before running the test, update the following in the test plan:

| Variable | Default Value | Description |
|----------|---------------|-------------|
| Server | `localhost` | Target server hostname |
| Port | `3000` | Target server port |
| Protocol | `http` | Protocol (http/https) |
| Email | `test@fake.com` | User login email |
| Password | `Aa@123` | User login password |

### Test Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| Number of Threads | 1 | Number of concurrent users |
| Ramp-Up Period | 1 second | Time to start all threads |
| Loop Count | 1 | Number of iterations |

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/order-flow-jmeter.git
cd order-flow-jmeter
```

2. Open the test plan in JMeter:
```bash
jmeter -t OrderFlow.jmx
```

Or run in non-GUI mode:
```bash
jmeter -n -t OrderFlow.jmx -l results.jtl -e -o report
```

## Running the Tests

### GUI Mode (for development/debugging)
```bash
jmeter -t OrderFlow.jmx
```

### Non-GUI Mode (for load testing)
```bash
jmeter -n -t OrderFlow.jmx -l results/results.jtl -e -o results/html-report
```

### With Custom Properties
```bash
jmeter -n -t OrderFlow.jmx \
  -Jserver=api.example.com \
  -Jport=443 \
  -Jprotocol=https \
  -l results.jtl
```

## Test Data Extraction

The test plan uses JSON extractors to capture:
- Authentication token
- User PIN code
- Branch ID
- Menu ID
- Category ID
- Item ID
- Complete item object with variants and modifiers

## Dynamic Order Creation

The test includes a Groovy script that dynamically builds order payloads based on:
- Menu item variants
- Required modifiers (respects minimum quantity rules)
- Available addon groups
- Item-specific configurations

## Reports

After running in non-GUI mode, view the HTML report:
```bash
open results/html-report/index.html
```

## Security Note

⚠️ **Important**: Never commit real credentials to the repository!

- Use JMeter variables or CSV files for sensitive data
- Add credential files to `.gitignore`
- Consider using environment variables or secure vaults

## Customization

### Modifying Thread Count
Edit the `ThreadGroup.num_threads` property in the test plan or use:
```bash
jmeter -n -t OrderFlow.jmx -Jthreads=10 -l results.jtl
```

### Adding Assertions
Consider adding:
- Response code assertions (200, 201, etc.)
- JSON assertion for response structure
- Response time assertions

### Load Testing Scenarios
Adjust the following for different scenarios:
- **Spike Testing**: High thread count, short ramp-up
- **Stress Testing**: Gradually increase thread count
- **Endurance Testing**: Moderate threads, high loop count

## Troubleshooting

### Common Issues

**Issue**: Connection refused
- **Solution**: Verify server URL, port, and protocol settings

**Issue**: Authentication failures
- **Solution**: Check credentials and token extraction

**Issue**: Empty variables
- **Solution**: Review JSON extractors and response structure

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

For questions or support, please open an issue in the GitHub repository.

## Acknowledgments

- Built with Apache JMeter
- Designed for API performance testing
- Supports CI/CD integration
