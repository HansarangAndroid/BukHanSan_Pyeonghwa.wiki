<p align="center">
<img src = "https://user-images.githubusercontent.com/56873136/115570797-60d41400-a2f9-11eb-80db-6b932b9597b5.gif" width = 26%> <img src = "https://user-images.githubusercontent.com/56873136/115291922-49c5e280-a190-11eb-8e50-e848f2da21f9.gif" width = 26%> <img src = "https://user-images.githubusercontent.com/56873136/115292093-8265bc00-a190-11eb-97d7-28557112c2a1.gif" width = 26%></p>


**<fragment_repository.xml>**
<img src ="https://user-images.githubusercontent.com/56873136/115995649-0eeffe80-a617-11eb-80cb-cca95e64f318.png">

**Data Classs는 Json To Kotlin Class를 이용하여 자동으로 생성하였습니다.**
<img src = "https://user-images.githubusercontent.com/56873136/115995735-67270080-a617-11eb-8a83-49ecfff1e738.png"><img src ="https://user-images.githubusercontent.com/56873136/115996251-7eff8400-a619-11eb-9833-3a1819c37280.png">

**<GithubRepoApiService.kt>**
```
interface GithubRepoApiService {  
    @GET("/users/{username}/repos")  
    fun getRepository(@Path("username") username: String?): Single<GithubRepoModel>  
}
```

**<GithubRepoDtaSource.kt>**
```
interface GithubRepoDataSource {  
    fun getGithubRepo(username: String?): Single<GithubRepoModel>  
}
```

**<GithubRepoDtaSourceImpl.kt>**
```
class GithubRepoRepositoryImpl @Inject constructor(  
    private val dataSource: GithubRepoDataSource  
): GithubRepoRepository {  
    override fun getGithubRepo(username: String?): Single<GithubRepoModel> {  
        return dataSource.getGithubRepo(username)  
    }  
}
```

**<GithubRepoRository.kt>**
```
interface GithubRepoRepository {  
    fun getGithubRepo(username: String?): Single<GithubRepoModel>  
}
```

**<GithubRepoRositoryImpl.kt>**
```
class GithubRepoRepositoryImpl @Inject constructor(  
    private val dataSource: GithubRepoDataSource  
): GithubRepoRepository {  
    override fun getGithubRepo(username: String?): Single<GithubRepoModel> {  
        return dataSource.getGithubRepo(username)  
    }  
}
```  

**DataSourceModule.kt, RepostoryModule.kt, RetrofitModule.kt에 각각 필요한 개체를 만드는 방법을 정의하였습니다.**
<img src = "https://user-images.githubusercontent.com/56873136/115996324-cbe35a80-a619-11eb-89c8-3c15361af2a3.png">

**GithubRepoViewModel.kt**

```
@SuppressLint("CheckResult")  
fun getGithubRepo() {  
    _repositories.postValue(UiState.loading(null))  
    repository.getGithubRepo(userName.value)  
        .subscribeOn(Schedulers.io())  
        .observeOn(AndroidSchedulers.mainThread())  
        .subscribe({  
  _repositories.postValue(UiState.success(it))  
        }, {  
 it.printStackTrace()  
            _repositories.postValue(UiState.error(null, it.message)) })  
}
```  
**ItemTouchCallback.kt**
```
class ItemTouchCallback(private val listener: ItemTouchListener): ItemTouchHelper.Callback() {  
    override fun getMovementFlags(  
        recyclerView: RecyclerView,  
  viewHolder: RecyclerView.ViewHolder  
    ): Int {  
        return makeMovementFlags(  
            ItemTouchHelper.UP or ItemTouchHelper.DOWN or ItemTouchHelper.START or ItemTouchHelper.END,  
  ItemTouchHelper.LEFT)  
    }  
    override fun onMove(  
        recyclerView: RecyclerView,  
  viewHolder: RecyclerView.ViewHolder,  
  target: RecyclerView.ViewHolder  
    ): Boolean {  
        listener.moveItem(viewHolder.adapterPosition, target.adapterPosition)  
        return true  
  }  
  
    override fun onSwiped(viewHolder: RecyclerView.ViewHolder, direction: Int) {  
        viewHolder?.adapterPosition?.let { listener.deleteItem(it) }  
  }  
  
    override fun isLongPressDragEnabled() = true  
 override fun isItemViewSwipeEnabled() = true  
}
```

**ItemTouchListener.kt**

```
interface ItemTouchListener {  
    fun deleteItem(position: Int)  
    fun moveItem(pos1: Int, pos2: Int)  
}
```
**GithubRepoViewModel.kt**
```
fun remapRepositories(currentPosition:Int, targetPosition: Int){  
    val datas = _repositories.value?.data  
  if (currentPosition< targetPosition){  
        for (i in currentPosition until targetPosition){  
            datas?.set(i, datas.set(i+1, datas[i]) )  
        }  
    } else {  
        for (i in currentPosition..targetPosition+1){  
            datas?.set(i, datas.set(i-1, datas[i]))  
        }  
    }  
}
```

Swipe삭제시 Dialog를 띄우고 확인을 누를시 삭제, 취소를 누르면 Swipe Cancel.

<img src ="https://user-images.githubusercontent.com/56873136/115996529-98ed9680-a61a-11eb-9200-af610b56195f.png">


**RepositoryFragment.kt**
Item 삭제시 삭제가 완료되었다는 SnackBar를 호출하고 Redo버튼을 누르면 트랜잭션 취소.

```
private fun showDeleteDialog(position: Int) {  
    val dialog = DeleteDialogFragment(object : DeleteDialogFragment.DeleteCallback {  
        override fun delete() {  
            githubRepoAdapter.notifyItemRemoved(position)  
            viewModel.removeRepository(position)  
            val snackbar = Snackbar.make(binding.root, "Repository removed Successfully", Snackbar.LENGTH_SHORT)  
            snackbar.setAction("Undo") {  
  recoverRepository(position)  
            }.show()  
        }  
        override fun cancel() {  
            githubRepoAdapter.notifyItemChanged(position)  
        }  
        override fun exit() {  
            githubRepoAdapter.notifyItemChanged(position)  
  
        }  
    })  
    dialog.show(childFragmentManager, "Delete Dialog")  
}
```