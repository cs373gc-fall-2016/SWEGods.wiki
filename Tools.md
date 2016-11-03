##Front-End

### Bootstrap

Bootstrap (getbootstrap.com/)  
jQuery (jquery.com/)

In order for Bootstrap and jQuery to work they will need to be added to the DOM using either CDN or downloading them and referencing them through a file path.

CDN:

    <!-- Latest compiled and minified CSS -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css"
    integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">

    <!-- Optional theme -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap-theme.min.css"
    integrity="sha384-rHyoN1iRsVXV4nD0JutlnGaslCJuC7uwjduW9SVrLvRYooPp2bWYgmgJQIXwl/Sp" crossorigin="anonymous">

    <!-- Latest compiled and minified JavaScript -->
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-
    Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>

FILE PATH:

    <!-- Bootstrap Core JavaScript -->
    <script src="static/js/bootstrap.js"></script>
    <script src="static/js/bootstrap.css"></script>

Bootstrap can also be downloaded using Bower or npm.

    $ bower install bootstrap
    $ npm install bootstrap@3

jQuery can also be downloaded directly or added using CDN.

The website’s structure is based on the four pillars, which consist of Gods, Heroes, Creatures and Myths.  The main page has a carousel, that is dependent on a jquery.js file,  bootstrap.css, and bootstrap.js.  The user is able to scroll through the four different pillars and click on the heading to take them to the pillar tables that list all the individual gods, heroes, creatures, or myths. 

This header below is required for the custom bootstrap carousel.

    <header id="myCarousel" class="carousel slide"></div>

Individual items are added to the carousel using:

    <li data-target="#myCarousel" data-slide-to="1">Gods</li>

Background Images:

    <div class="item active">
       <!-- Set the first background image using inline CSS below. -->
          <div class="fill" style="background-image:url('static/img/zeus.jpg');"></div>
             <div class="carousel-caption">
                <h2><a href="/gods" style="color: white;">Gods</a></h2>
          </div>
    </div>

Make sure to use class=”fill” to fill the whole container and background-image to fill the container with the resource image.

The Users are also able to navigate the website through the navigation bar provided by Bootstrap.  The Navigation bar contains links to the main page, which is “Greek Mythology.”  The rest of the links will allow the user to navigate to the Gods, Heroes, Creatures, and Myths.  

Bootstraps custom navigation bar is instantiated using class=”navbar”

    <nav class="navbar navbar-inverse navbar-fixed-top" role="navigation"></nav>

Individual navigation endpoints can be added as list items and referenced using a file path.

    <ul class="nav navbar-nav">
       <li>
           <a href="/static/gods.html">Gods</a>
       </li>
    </ul>

To display the individual gods, heroes, creatures, and myths we have used Bootstrap’s grid layout system.  Bootstrap works by letting the developer set containers, rows, and columns.  Containers set your sites content and help to align the grid system.  Rows are horizontal groups of columns that align your columns properly.  Columns indicate the number of columns you want to set in a row out of a possible 12 columns. 

In this case we are setting two columns of size 8 and 4.

    <div class="container">
      <div class="row">
         <div class="col-sm-8">
            One
         </div>
         <div class="col-sm-4">
            Two
         </div>
      </div>
    </div>

The individual detail pages also use bootstrap list group to display Info found in the columns of a specific hero, god, creature, or myth.  List groups require class=”list-group” and individual headers and text values are add to <header> and <p> elements wrapped in an <a> element.

    <div class="list-group">
       <a href="#" class="list-group-item list-group-item-action">
          <h5 class="list-group-item-heading">Type</h5>
             <p class="list-group-item-text">Giant</p>
          </a>
    </div>
    
### React

https://facebook.github.io/react/

We are using React to design our interactive UI portion of our website.  Our website is using React to to display a standard Navigation bar across all pages and an interactive Table that displays attribute data for all four pillars of our project.  

React can be installed with npm.

     npm install --save react react-dom

If you are using a CDN react and react-dom can be installed by the distribution folder below.

    <script src="https://unpkg.com/react@15/dist/react.js"></script>
    <script src="https://unpkg.com/react-dom@15/dist/react-dom.js"></script>

In order to write react components you will need to use ES6 and JSX in your JavaScript files used to render a component.  These will need to be compiled into ES5 so that they can be displayed in browser.  Babel is recommended to be used as the compiler to ES6 to ES5.  Babel can be installed using npm.  For our purpose we have decided to just download the standalone version of babel and src it in our DOM. 

    <script src="/static/js/babel-browser.min.js"></script> 

The simplest way that a React component can be rendered is by using ReactDOM.render().  Lets say this code is found in a root.js file.

    ReactDOM.render(
      <h1>Hello, world!</h1>,
      document.getElementById('root')
    );

The 'root' element seen in getElementById() is the the name of an id set in an html element, such as div.  This id would be set in a html file and the js or jsx file containg the above code would be sourced in using to that html page.  The code below would be in a index.html file.

    <body>
        <div id="root"></div>
        <script type="text/babel" src="/static/js/.js"></script>
    </body>

The html element observed in root.js would then be rendered inside the the div element containing id='root' in the index.html file.  

If you are going the route of using npm and a bundler,such as bower or webpack, you will need to install babel-preset-react and babel-preset-es2015 and enable them in the .babelrc file.


Side note about jsx or js:

If you are going to use a class inside any of the html elements inside a js or jsx file, class will have to be replaced with className.  Otherwise the styling will not be applied to that element.  This becomes very important when trying to add Bootstrap styling to your html elements.  For example:

Change:

     <nav class="navbar navbar-inverse navbar-fixed-top" role="navigation">

To:

     <nav className="navbar navbar-inverse navbar-fixed-top" role="navigation">

If you are also attempting to add inline styling using the style attribute, this will have to be done in a very specific format for the styling to be applied when rendered. Style attribute should be applied as seen below.

     <div style={{marginTop: 50 + 'px'}}


### React Bootstrap Table

http://allenfang.github.io/react-bootstrap-table/index.html

To display our pillars data we used the a Bootstrap table developed using React.  The table has the ability to sort, filter, and search for data within the table. It also comes with the ability to paginate the data as well.  It's fairly easy to implement.  The only down side is that it is difficult to link items in the table to other pages.

The UMD build is available at:

    <script src="https://npmcdn.com/react-bootstrap-table/dist/react-bootstrap-table.js"></script>

or it can also be installed using npm:

    npm install react-bootstrap-table --save

It is rendered like any other React component using React.render()

    var products = [{
      id: 1,
      name: "Item name 1",
      price: 100
      },{
      id: 2,
      name: "Item name 2",
      price: 100
    };

    function priceFormatter(cell, row){
      return '<i class="glyphicon glyphicon-usd"></i> ' + cell;
    }

    React.render(
      <BootstrapTable data={products} striped={true} hover={true}>
          <TableHeaderColumn dataField="id" isKey={true} dataAlign="center" dataSort={true}>Product    ID</TableHeaderColumn>
          <TableHeaderColumn dataField="name" dataSort={true}>Product Name</TableHeaderColumn>
          <TableHeaderColumn dataField="price" dataFormat={priceFormatter}>Product Price</TableHeaderColumn>
      </BootstrapTable>,
      document.getElementById("app")
    );

The columns in the Table are being populated by the elements found inside the products based on the dataField value of the Table column that pairs to the key value pair of a products object.