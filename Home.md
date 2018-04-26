# Welcome to the validators wiki!

Validators is a Java library for [Bean validation](http://beanvalidation.org/) covering common validation scenarios without the baggage of additional third-party dependencies.

## Components

### 1) DateTime Constraint
Use the ```@DateTime``` constraint to validate that a sequence of characters matches at least one of the date patterns provided.

```java
class TestBean {
    @DateTime(patterns = "yyyy-MM-dd", message = "Invalid ISO date")
    String isoDate;

    public Date getParsedIsoDate() {
        try {
            return new SimpleDateFormat("yyyy-MM-dd").parse(isoDate);
        } catch (ParseException e) {
            // Exception will not occur if the bean instance has been validated successfully.
        }
        return null;
    }
}
```

### 2) Expression Constraint
The ```@Expression``` constraint should be used in scenarios where either multiple fields must be considered or where slightly more complicated logic is necessary to check for an individual field's validity. The annotation's ```value``` attribute must contain a value Java EL expression that evaluates to a boolean value. The item being annotated (field or class) can be referenced in the expression string as 'self'. Values referenced in the expression must be available to the EL runtime, typically via public "getter" methods.

For example, it is a common requirement for users to provide a password confirmation when creating a new system account or when changing passwords. Using the ```@Expression``` annotation, a simple check for equality can be performed and, if ```false``` is the result, the 'newPasswordConfirmation' field will be identified as the offending value.

```java
@Expression(value   = "self.newPassword eq self.newPasswordConfirmation", 
            node    = "newPasswordConfirmation",
            message = "Password confirmation must match new password")
class PasswordBean {
    @NotNull
    private String newPassword;
    @NotNull
    private String newPasswordConfirmation;

    public String getNewPassword() {
        return newPassword;
    }

    public String getNewPasswordConfirmation() {
        return newPasswordConfirmation;
    }
    ...
}
```