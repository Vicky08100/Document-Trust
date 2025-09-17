Document Authentication Registry Smart Contract

## Summary
Implements a comprehensive blockchain-based document verification platform on Stacks blockchain using Clarity smart contract language.

## Features Added
- **Document Registration**: Secure registration with SHA-256 hash verification
- **Multi-party Verification**: Designated verifiers with granular permission controls
- **Version Control**: Document revision tracking with immutable audit trails
- **Access Management**: Read and verification permission system
- **Lifecycle Management**: Complete document workflow from registration to verification

## Technical Details
- **Language**: Clarity smart contract
- **Storage**: Two primary maps for document registry and verifier permissions
- **Validation**: Comprehensive input validation for all parameters
- **Security**: Access control enforced at contract level
- **Error Handling**: 11 distinct error codes with descriptive constants

## Contract Functions
### Public Functions (8)
- `register-new-document` - Register new documents
- `update-document-revision` - Update existing documents
- `verify-document` - Verify documents (verifiers only)
- `reject-document-verification` - Reject verification (verifiers only)
- `grant-verifier-access` - Assign verifier permissions (owners only)
- `revoke-verifier-access` - Remove verifier permissions (owners only)

### Read-Only Functions (3)
- `get-document-details` - Retrieve document information
- `get-verifier-permissions` - Check verifier status
- `check-document-exists` - Verify document existence

## Security Review
- Input validation on all parameters
- Access control enforced for sensitive operations
- Immutable document locking after verification
- Protection against unauthorized modifications