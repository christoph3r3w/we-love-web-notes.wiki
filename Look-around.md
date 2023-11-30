I checked out the repositories of Gita, Anna-Kyra, and Patrick

# Gita

## HTML
## CSS
## Javascript

# Anna-kyra

## HTML
## CSS
## Javascript

# Patrick

## HTML
## CSS
## Javascript


* I find it interesting to see how they apply JavaScript to toggle between states since I look forward to do the same.
* Also their code is way more visible than mine and I would like to adopt that style.

# personally 

I would like to see people use nested selectors more since it's a really handy way to keep your code DRY.
> for example : 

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