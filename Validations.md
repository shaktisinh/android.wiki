###isEmpty or isNull

```java
private boolean isEmptyOrNull(String text) {
	if (text!= null && !TextUtils.isEmpty(text)) {
		return true;
	}
	return false;
}
```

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

###Phone Number Validation

```java
private boolean isValidPhoneNumber(String phone) {
	if (phone!= null && (phone.length() > 6 || phone.length() < 13)) {
		return PhoneNumberUtils.isGlobalPhoneNumber(phone);
	}
	return false;
}
```