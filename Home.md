###Email id Validation

```java
private boolean isValidEmailID(String email) {
	String PATTERN = "^[_A-Za-z0-9-\\+]+(\\.[_A-Za-z0-9-]+)*@"+ "[A-Za-z0-9-]+(\\.[A-Za-z0-9]+)*(\\.[A-Za-z]{2,})$";
	Pattern pattern = Pattern.compile(PATTERN);
	Matcher matcher = pattern.matcher(email);
	return matcher.matches();
}
```

###Password Validation

```java
private boolean isValidPassword(String password) {
	if (password!= null && password.length() > 6) {
		return true;
	}
	return false;
}
```