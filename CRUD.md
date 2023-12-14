# ApiClient.kt

class ApiClient {
    private var baseUrl = "https://verify.infraveo.com/api/"
    private var getClient: Retrofit? = Retrofit.Builder().baseUrl(baseUrl)
                                .addConverterFactory(GsonConverterFactory.create()).build()
    var apiInterface: ApiInterface = getClient!!.create(ApiInterface::class.java)
}

# ApiInterface.kt

interface ApiInterface {

    @GET("userlist.php")
    fun getUser(): Call<ArrayList<user>>

}

# user.kt

data class user(
    val username: String,
    val email: String,
    val profile: String
)

# Adapter.kt

package com.app.learnapi

import android.content.Context
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.ImageView
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView
import com.squareup.picasso.Picasso

class Adapter(val chats: ArrayList<user>, val context: Context) : RecyclerView.Adapter<Adapter.MyClass>() {
    class MyClass(v: View) : RecyclerView.ViewHolder(v) {
        var user = v.findViewById<TextView>(R.id.textView)
        var email = v.findViewById<TextView>(R.id.textView2)
        var img = v.findViewById<ImageView>(R.id.imageView)
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): MyClass =
        MyClass(LayoutInflater.from(context).inflate(R.layout.layout, parent, false))

    override fun getItemCount(): Int = chats.size

    override fun onBindViewHolder(holder: MyClass, position: Int) {
        holder.user.text = chats[position].username
        holder.email.text = chats[position].email
        Picasso.get().load(chats[position].profile).placeholder(R.drawable.ic_launcher_background)
            .into(holder.img)
    }
}

# MainActivity.kt

val api = ApiClient().apiInterface
api.getUser().enqueue(object : Callback<ArrayList<user>> {
    override fun onResponse(
        call: Call<ArrayList<user>>,
        response: Response<ArrayList<user>>
    ) {
        rv.adapter = response.body()?.let { Adapter(it, this@MainActivity) }
    }

    override fun onFailure(call: Call<ArrayList<user>>, t: Throwable) {

    }
})
