## AWS CLI Commands for IAM

### IAM Users

- **List Users:** `aws iam list-users`
- **Get User Details:** `aws iam get-user --user-name <username>`
- **Create User:** `aws iam create-user --user-name <username>`
- **Delete User:** `aws iam delete-user --user-name <username>`
- **Update User:** `aws iam update-user --user-name <current-username> --new-user-name <new-username>`

### IAM Groups

- **List Groups:** `aws iam list-groups`
- **Create Group:** `aws iam create-group --group-name <group-name>`
- **Delete Group:** `aws iam delete-group --group-name <group-name>`
- **Add User to Group:** `aws iam add-user-to-group --group-name <group-name> --user-name <username>`
- **Remove User from Group:** `aws iam remove-user-from-group --group-name <group-name> --user-name <username>`

### IAM Roles

- **List Roles:** `aws iam list-roles`
- **Create Role:** `aws iam create-role --role-name <role-name> --assume-role-policy-document file://<policy-document.json>`
- **Delete Role:** `aws iam delete-role --role-name <role-name>`
- **Attach Policy to Role:** `aws iam attach-role-policy --role-name <role-name> --policy-arn <policy-arn>`
- **Detach Policy from Role:** `aws iam detach-role-policy --role-name <role-name> --policy-arn <policy-arn>`

### IAM Policies

- **List Policies:** `aws iam list-policies`
- **Create Policy:** `aws iam create-policy --policy-name <policy-name> --policy-document file://<policy-document.json>`
- **Delete Policy:** `aws iam delete-policy --policy-arn <policy-arn>`
- **Attach Policy to Role:** `aws iam attach-role-policy --role-name <role-name> --policy-arn <policy-arn>`
- **Detach Policy from Role:** `aws iam detach-role-policy --role-name <role-name> --policy-arn <policy-arn>`

### IAM Access Keys

- **Create Access Key:** `aws iam create-access-key --user-name <username>`
- **List Access Keys:** `aws iam list-access-keys --user-name <username>`
- **Delete Access Key:** `aws iam delete-access-key --user-name <username> --access-key-id <access-key-id>`

