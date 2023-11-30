I checked out the repositories of Gita, Anna-Kyra, and Ronaldo

# Gita

I think Gita has a clear and concise way of constructing and documenting her work. She is skilled and capable of executing the bulk of code pretty fast. So I'm fascinated to see through her repositories how she translates her process clearly in her documentation.
 

![Screenshot 2023-11-30 190056](https://github.com/christoph3r3w/we-love-web-notes/assets/144007933/90df4551-a935-41de-8afa-b93cc6338ade)
> She uses videos to show her progress 

> Wiki example : https://github.com/gitazeinstra/the-client-website/wiki/%F0%9F%9B%A0%EF%B8%8F-Bouwen

Something that she does that I would like to do, is the integration of libraries and JavaScript. She seems comfortable with adding/integrating them to reach the results she desires
~~~JavaScript
AOS.init({
    duration: 1200,
})


const navbar = document.querySelector('.navbar');
const scrollBtn = document.querySelector('.scroll-up')


window.addEventListener('scroll', function () {
    const scrollTop = window.scrollY;


    if (scrollTop > 60) { // You can adjust this value to determine when the navbar becomes sticky
        navbar.classList.add('solid');
        scrollBtn.style.display = "block";
    } else {
        navbar.classList.remove('solid');
        scrollBtn.style.display = "none";
    }
});
 ~~~

And Apparently she is also good at naming her selectors

~~~ css
.footer-text a:nth-of-type(1) {
    color: var(--darkblue);
    font-weight: 600;
}


.footer-rights {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    margin: 0 8rem 0 8rem;
}


.footer-rights p,
.footer-rights-links a{
    color: var(--lightgrey);
}


.footer-rights-links a:nth-of-type(1) {
    margin-right: 1rem;
}


/*scroll up button*/
.scroll-up {
    display: none;
    position: fixed;
    bottom: 20px;
    right: 30px;
    font-size: 30px;
    background-color: var(--green);
    color: white;
    border-radius: var(--round-corners);
    transition: var(--color-transition);
    text-decoration: none;
    width: 3.5rem;
    height: 3.5rem;
    text-align: center;
    padding: 9px;
}


.scroll-up:hover {
    background-color: var(--darkblue);
}

~~~


sources

> AOS : https://michalsnik.github.io/aos/

> Her wiki : https://github.com/gitazeinstra/look-and-feel-corporate-identity




# Anna-kyra

Anna-Kyra is able to quickly create design concepts and I find it fascinating. She can choose colors and a general aesthetic for her works that is purposeful and intriguing. I think because of this most of the websites she created or she worked on always looked ready to use. especially the last one she was working on in the team for the corporate identity, it looks like a good internal tool for a company.

![Screenshot 2023-11-30 223843](https://github.com/christoph3r3w/we-love-web-notes/assets/144007933/d6c6b29c-704c-43ca-8a8f-b0a9c9e1b57b)

> sources : https://github.com/Anna-Kyra/look-and-feel-corporate-identity


# Ronaldo

Something that Ronaldo does that I don't do is working inline, but I'm impressed. He does so in a way that it’s easy to navigate through by making sure everything has a title or description attached to it. On the website it seems like there are a lot of components but it is easy to link what is what by his descriptions, so pretty clear semantics.

> description example 

~~~html
    <!--=============== REMIXICONS ===============-->
    <link href="https://cdn.jsdelivr.net/npm/remixicon@2.5.0/fonts/remixicon.css" rel="stylesheet">


    <!--=============== GOOGLE ICONS ===============-->
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" />

 ~~~

~~~ html
        <!-- === EXPERTISE === -->


        <section class="expertise section" id="expertise">
            <h2 class="section__title">Waarom b-rain</h2>


            <div class="expertise__wrapper"> 
~~~

~~~html
        <!-- === TEAM ON BIGGER SCREEN === -->


        <section class="team2 discover" id="team2">


            <h2 class="team2__title">Regenton App</h2>
         <img src="bRain regenton App.png" alt="">
         
        


        
         


        <!-- === CONTACT === -->


        <section class="contact section" id="experience">
            <div class="contact__container container grid">
                <div class="contact__data">
                    <h2 class="contact_text"> We houden van korte lijntjes, <br class="br1"> jij toch ook?<br>
                        <br>Kom met ons in gesprek!<br> 
~~~

> inline example 

~~~html
            @media (max-width: 768px) {
            .navbar__toggle {
                display: flex;
            }


            .navbar__menu {
                display: flexbox;
                flex-direction: column;
                position: absolute;
                top: 60px; /* Adjust as needed */
                left: 0;
                background-color: #333;
                z-index: 1;
            }


            .navbar__menu.active {
                display: flex;
            }


            .navbar__item {
                margin: 10px 0;
            }
        }
    </style>
</head>
<body>


<nav class="navbar">
    <div class="navbar__container">
        <a href="#home" class="nav__logo"><img src="assets/img/logo_spatwater.png" alt="Logo"></a>
        <div class="navbar__toggle" id="mobile-menu">
            <span class="bar"></span>
            <span class="bar"></span>
            <span class="bar"></span>
        </div>
        <ul class="navbar__menu">
            <li class="navbar__item"> display: flex;
        }

 ~~~



* I find it interesting to see how they apply JavaScript to toggle between states since I look forward to do the same.
* Also their code is way more visible than mine and I would like to adopt that style.

# personally 

I would like to see people use nested selectors more since it's a handy way to keep your code DRY.
> example : 

~~~css .glass li{


    &:nth-of-type(n){ 
        order:0;
        cursor: pointer;
    > .details.container{
        flex-grow: 1;
        
    >.cards{
        display: flex;
        width: 100%;
        >:nth-child(1){
           width: 70%;
            >h1{
                font-size: 2.5rem;
            }
            >p{
                font-size: 1.2rem;
            }


        }
        /* date */
        >:nth-child(2) {
        width: 30%;
        display: grid;
        place-content: center;
        
        >p {
            display: flex;  
            width:      100%;
            &:nth-last-of-type(n+2){
                border-bottom: solid;
            }
        }
        >p span{
            flex-grow: 1;
            color: var(--white);
            font-size: clamp(1rem,4.5rem,10cqh);
        }


        }


    } } } 

~~~

: https://github.com/christoph3r3w/MiddenWest-client-website/blob/f7560d349a8d6a681c022a6326e35869c5486af7/styles/test-filter.css#L422-L471

> Mdn source https://developer.mozilla.org/en-US/docs/Web/CSS/Nesting_selector