# Design Notes

## Architecture

The application follows a simple modular architecture.

- app.py: User interface
- library.py: Business logic
- test_library.py: Automated testing

## Data Storage

Books are stored using a Python dictionary.

## Error Handling

Try-except blocks handle invalid operations.

## Logging

The logging module records successful operations,
warnings and errors in logs/library.log.

## Validation

Empty fields, duplicate IDs and invalid book
operations are handled.

## Testing

Unittest is used to verify core functionality.

## Future Improvements

- SQLite database
- User authentication
- Fine calculation
- Web interface