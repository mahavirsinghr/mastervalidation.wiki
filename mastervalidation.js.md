function formValidator()
{
	var name = document.getElementById('txtName');
	var dob = document.getElementById('txtDob');
	var phone = document.getElementById('txtPhone');
	var mobile = document.getElementById('txtMobile');
	var aboutme = document.getElementById('txtAboutMe');
	var hno = document.getElementById('txtHno');
	var address1 = document.getElementById('txtAddress1');
	var address2 = document.getElementById('txtAddress2');
	var city = document.getElementById('txtCity');
	var state = document.getElementById('selState');
	var country = document.getElementById('txtCountry');
	var zip = document.getElementById('txtZip');
	var helperMsg1="you can not keep it blank";
	x1=isName(name, "Please enter only letters for your name");
	x2=isDate(dob, "Please enter only digits and forwardslash");
	x3=isPhone(phone, "Please enter phone no. in format as statecode+phoneno with no space");
	x4=isMobile(mobile, "Please enter mobile no. in format as +91-10 Digits");
	x5=isAboutMe(aboutme, "Please enter the text only");
	x6=isAddress1(address1, "Please enter address1 in text form");
	x7=isAddress2(address2, "Please enter address2 in text form");
	x8=isCity(city, "Please write city name in alphabetic format");
	x9=isZip(zip, "Please enter the pin code in a numeric format");
	if(x1 && x2 && x3 && x4 && x5 && x6 && x7 && x8 && x9)
	{
		return true;
	}
	else
	{
		return false;
	}
function isName(elem, helperMsg)
{
	var alphaExp = /^[a-zA-Z ]{2,30}$/;
	if(elem.value.match(alphaExp))
	{
		x=document.getElementById('ptxtName');
		x.innerHTML="";
		x.style.color='red';
		elem.focus();
		return true;
	}
	else
	{
		x=document.getElementById('ptxtName');
		x.innerHTML=helperMsg;
		x.style.color='red';
		elem.focus();
		return false;
	}
}
function isDate(elem, helperMsg)
{
	var date = /(\d+)(-|\/)(\d+)(?:-|\/)(?:(\d+)\s+(\d+):(\d+)(?::(\d+))?(?:\.(\d+))?)?/;
	if(elem.value.match(date))
	{
		x=document.getElementById('ptxtDob');
		x.innerHTML="";
		x.style.color='red';
		elem.focus();
		return true;
	}
	else
	{
		x=document.getElementById('ptxtDob');
		x.innerHTML=helperMsg;
		x.style.color='red';
		elem.focus();
		return false;
	}

}
function isPhone(elem, helperMsg)
{
	var numericExpression = /^[(]{0,1}[0-9]{4}[)]{0,1}[-\s\.]{0,1}[0-9]{3}[-\s\.]{0,1}[0-9]{4}$/;
	if(elem.value.match(numericExpression))
	{
		x=document.getElementById('ptxtPhone');
		x.innerHTML="";
		x.style.color='red';
		elem.focus();
		return true;
	}
	else
	{
		x=document.getElementById('ptxtPhone');
		x.innerHTML=helperMsg;
		x.style.color='red';
		elem.focus();
		return false;
	}

}
function isMobile(elem, helperMsg)
{
	var numericExpression = /^\+\d{1,3}-\d{9,10}$/;
	if(elem.value.match(numericExpression))
	{
		x=document.getElementById('ptxtMobile');
		x.innerHTML="";
		x.style.color='red';
		elem.focus();
		return true;
	}
	else
	{
		x=document.getElementById('ptxtMobile');
		x.innerHTML=helperMsg;
		x.style.color='red';
		elem.focus();
		return false;
	}

}
function isAboutMe(elem, helperMsg)
{
	var alphaExp = /^[-\sa-zA-Z]+$/;
	if(elem.value.match(alphaExp))
	{
		x=document.getElementById('ptxtAboutMe');
		x.innerHTML="";
		x.style.color='red';
		elem.focus();
		return true;
	}
	else
	{
		x=document.getElementById('ptxtAboutMe');
		x.innerHTML=helperMsg;
		x.style.color='red';
		elem.focus();
		return false;
	}

}
function isAddress1(elem, helperMsg)
{
	var alphaExp = /^[a-z\d\-_\s]+$/i;
	if(elem.value.match(alphaExp))
	{
		x=document.getElementById('ptxtAddress1');
		x.innerHTML="";
		x.style.color='red';
		elem.focus();
		return true;
	}
	else
	{
		x=document.getElementById('ptxtAddress1');
		x.innerHTML=helperMsg;
		x.style.color='red';
		elem.focus();
		return false;
	}
}
function isAddress2(elem, helperMsg)
{
	var alphaExp = /^[a-z\d\-_\s]+$/i;
	if(elem.value.match(alphaExp))
	{
		x=document.getElementById('ptxtAddress2');
		x.innerHTML="";
		x.style.color='red';
		elem.focus();
		return true;
	}
	else
	{
		x=document.getElementById('ptxtAddress2');
		x.innerHTML=helperMsg;
		x.style.color='red';
		elem.focus();
		return false;
	}
}
function isCity(elem, helperMsg)
{
	var alphaExp = /^[a-zA-Z]+$/;
	if(elem.value.match(alphaExp))
	{
		x=document.getElementById('ptxtCity');
		x.innerHTML="";
		x.style.color='red';
		elem.focus();
		return true;
	}
	else
	{
		x=document.getElementById('ptxtCity');
		x.innerHTML=helperMsg;
		x.style.color='red';
		elem.focus();
		return false;
	}
}
function isZip(elem, helperMsg)
{
	var numericExpression = /(^\d{5}$)|(^\d{5}-\d{4}$)|(([a-z0-9]{8})*$)/;
	if(elem.value.match(numericExpression))
	{
		x=document.getElementById('ptxtZip');
		x.innerHTML="";
		x.style.color='red';
		elem.focus();
		return true;
	}
	else
	{
		x=document.getElementById('ptxtZip');
       	x.innerHTML=helperMsg;
		x.style.color='red';
		elem.focus();
		return false;
	}
}
}