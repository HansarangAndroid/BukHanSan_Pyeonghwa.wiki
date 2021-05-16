
<p align="center">
<img src = "https://user-images.githubusercontent.com/56873136/118261450-87e3c700-b4ee-11eb-8d2b-9737ef886547.gif" width = 26%>   <img src = "https://user-images.githubusercontent.com/56873136/118262639-21f83f00-b4f0-11eb-8f45-ca76af74e454.gif" width = 26%>  <img src = "https://user-images.githubusercontent.com/56873136/118262409-d34aa500-b4ef-11eb-8f79-9a28e9f69c7c.gif" width = 26%></p>
  
  
### 👋 SignUpFragment  
✅ Eamil, Password, Nickname, PhoneNumber, Birthday는 EditText를 통해 입력받도록 하였습니다.  
✅ Birthday EditText는 Focus를 막아두고, 클릭시 Spinner가 포함된 Dialog를 호출하여 생년월일을 선택하는 방법으로 구성하였습니다.  
✅ Sex(성별)은 RadioGroup 안에 RadioButton으로 선언하고 하나만 선택될 수 있도록 하였습니다.  
  
**< fragment_sign_up.xml >**
```
<com.google.android.material.textfield.TextInputLayout  
    android:id="@+id/textinput_birth"  
    style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"  
    android:layout_width="0dp"  
    android:layout_height="wrap_content"  
    android:layout_marginTop="13dp"  
    app:layout_constraintEnd_toEndOf="@id/textinput_phone"  
    app:layout_constraintStart_toStartOf="@+id/textinput_phone"  
    app:layout_constraintTop_toBottomOf="@id/textinput_phone">  
  
 <com.google.android.material.textfield.TextInputEditText  	
    android:id="@+id/edittext_birth"  
    android:layout_width="match_parent"  
    android:layout_height="wrap_content"  
    android:hint="Birthday"  
    android:text="@={viewModel.birthday}"  
    android:focusable="false"  
    android:inputType="number"  
    android:textSize="13sp" />  
</com.google.android.material.textfield.TextInputLayout>
```
  
  
**< SignUpFragment.kt >**

```
private fun selectBirthday() {  
    binding.edittextBirth.setOnClickListener {  
        val datePicker = DatePickerDialog(object : DialogInterface{  
            override fun applyDate(year: String, month: String, day: String) {  
                binding.edittextBirth.setText("$year-$month-$day")  
            }  
        })  
        datePicker.show(requireParentFragment().parentFragmentManager, "picker")  
    }  
}
```



### 🔍 InputChecker

✅ InputChecker를 별도로 생성하였습니다.  
✅ 필요한 데이터가 모두 작성되었는지 체크하는 메서드와, 입력된 이메일이 유요한 패턴인지 검사하는 메서드를 추가하였습니다.  
  
![image](https://user-images.githubusercontent.com/56873136/118256693-bc548480-b4e8-11eb-8300-288b5d43a119.png)

  
**SignUpViewModel.kt**  
    
```
fun checkEmailValidation(): Boolean {  
    return checkEmailPattern(email.value ?: "")  
}  
  
fun getBlankValue() {  
    val list = listOf(email, password, nickname, birthday, sex)  
    _isValueEmpty.value = checkBlank(list) <= 0  
}
```  

### 📑 RequestSignUp.kt / ResponseSignUp.kt  

✅ 서버에 요청하고 응답받을 형식에 따라 Data Class를 다음과 같이 정의해주었습니다.  
  
```
data class RequestSignUp(  
    val email: String?,  
	val password: String?,  
    val sex: String?,  
    val nickname: String?,  
    val phone: String?,  
    val birth: String?  
)
```

```
data class ResponseSingUp(  
    val success: Boolean,  
    val message: String,  
    val data: Data  
) {  
    data class Data(  
        val nickname: String  
    )  
}
```

### 📡 SignUpApiServce.kt  

✅ 앞서 만들었던 RequestSignUp을 Body로 넘겨주는 POST요청을 합니다.  
✅ Rxjava문법을 이용하고 있기 때문에 응답 객체는 Single로 선언해주었습니다.  
  
```
interface SignUpApiService {  
    @POST("login/signup")  
    fun signup(@Body body: RequestSignUp): Single<ResponseSingUp>  
}
```  
  
### 🕋 DataSource.kt / RepositoryImpl.kt

```
interface SignUpRespository {  
    fun signUp(requestSignUp: RequestSignUp): Single<ResponseSingUp>  
}

class SignUpRepositoryImpl @Inject constructor(  
    private val dataSource: SignUpDataSource  
): SignUpRespository {  
    override fun signUp(requestSignUp: RequestSignUp): Single<ResponseSingUp> =  
        dataSource.signUp(requestSignUp)  
}
```

### 💡 SignUpViewModel.kt
  
```
fun getSignUpResult() {  
    addDisposable(  
        signUpRepository.signUp(  
            RequestSignUp(  
                email = email.value,  
			    password = password.value,  
			    sex = sex.value,  
			    nickname = nickname.value,  
			    phone = phoneNumber.value,  
			    birth = birthday.value  
		    )  
        ).subscribeOn(Schedulers.io())  
            .observeOn(AndroidSchedulers.mainThread())  
            .subscribe({  
		    	_isSuccessed.postValue(it.success)  
            }, {  
			    _isSuccessed.postValue(false)  
            })  
     )  
}
```

  
### 🔓 Log In도 같은 로직으로 구현하였습니다.  
  
### 🔨 Github User / Repository  Data Layer 수정  

지난 과제에서는 api를 통해 가져오는 데이터를 Repository에서 그대로 뿌려주었습니다.  

뷰와 서버 통신의 로직의 결합도를 낮추기 위해 View에서만 사용하는 별도의 Entity를 구성하였습니다.  

서버에서 보내준 Response Data를 Entity로 Mapping하여 View에 적용합니다.  
  
```
data class GithubRepositoryModel (  
    val repositoryName : String?,  
	 val description: String?,  
	 var language: String?,  
	 val url: String?  
)
```
  
```
data class ResponseRepository(
	//중략
) {
	fun toRepository() = GithubRepositoryModel (  
	    repositoryName = name,  
		description = description,  
	    language = language.toString(),  
		url = html_url  
	)
}
```

### 🔨Composite Disposable 관리를 위한 BaseViewModel 작성

✅ RxJava의 구독, 발행 패턴에서 야기할 수 있는 메모리 누수를 막기 위해 CompositeDisposable을 사용하였습니다.  

✅ CompositeDisposable 클래스를 이용하면 발행한 모든 구독을 안드로이드 라이프사이클에 맞춰 한번에 모두 해제할 수 있습니다.

✅ 안드로이드의 View가 Destroy될 때 composite disposable을 해제 시켜주었습니다.  

```
abstract class BaseViewModel: ViewModel() {  
    private val compositeDisposable = CompositeDisposable()  
  
    protected fun addDisposable(disposable: Disposable) {  
        compositeDisposable.add(disposable)  
    }  
  
    override fun onCleared() {  
        compositeDisposable.dispose()  
        super.onCleared()  
    }  
}
```  