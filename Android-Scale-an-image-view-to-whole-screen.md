**Android Scale an image view to whole screen**

           <ImageView
           android:id="@+id/imageView4"
           android:layout_width="match_parent"
           android:layout_height="match_parent"
           android:adjustViewBounds="true"
           
           android:scaleType="fitXY"  //this line here will eliminate extra white spaces on top and bottom of image and enlarge image to fill the screen.

           app:layout_constraintStart_toStartOf="parent"
           app:layout_constraintTop_toTopOf="parent"
           app:srcCompat="@mipmap/welcomeimgveneno" />