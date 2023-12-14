### ApiClient Class
```kotlin
public class ApiClient {
    class ApiClient {
    private var baseUrl = "https://verify.infraveo.com/api/";
    private var getClient: Retrofit? = Retrofit.Builder().baseUrl(baseUrl)
                                .addConverterFactory(GsonConverterFactory.create()).build()
    var apiInterface: ApiInterface = getClient!!.create(ApiInterface::class.java)
}
```

### ApiInterface Interface
```kotlin
interface ApiInterface {

    @GET("api/userlist.php")
    fun getdata(): Call<ArrayList<DATAItem>>

    @POST("api/postdata.php")
    fun postData( 
        @Field("field1") field1: String,
        @Field("field2") field2: Int
    ): Call<ArrayList<user>>

    @POST("api/postdata.php")
    fun postData(
        @Body data: YourDataClass
    ): Call<ArrayList<user>>

}
```

## MainActivity Class
```kotlin 
         val api=ApiClient().apiInterface
       api.getUser().enqueue(object :Callback<ArrayList<user>>{
            override fun onResponse(
                call: Call<ArrayList<user>>,
                response: Response<ArrayList<user>>
            ) {
                rv.adapter= response.body()?.let { Adapter(it,this@MainActivity) }
             }
            override fun onFailure(call: Call<ArrayList<user>>, t: Throwable) {

            }
        })

```

## Adapter Class
```kotlin
class myAdapter(val chats: ArrayList<DATAItem>, val context : Context?):
    RecyclerView.Adapter<myAdapter.Myclass>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): Myclass {
        val view=LayoutInflater.from(context).inflate(R.layout.chatlist,parent,false)
        return Myclass(view)
    }

    override fun onBindViewHolder(holder: Myclass, position: Int) {
        holder.name.text=chats.get(position).username
        holder.email.text=chats.get(position).email
        Picasso.get().load(chats.get(position).profile).into(holder.profile)
    }

    override fun getItemCount(): Int {
        return chats.size
    }

    class Myclass (v: View):RecyclerView.ViewHolder(v){
        var name=v.findViewById<TextView>(R.id.name)
        var email=v.findViewById<TextView>(R.id.email)
        var profile=v.findViewById<ImageView>(R.id.imageView)
    }
}
```

## Documentation
[Documentation](https://square.github.io/retrofit/)

## Author
- Nikhil Prajapati