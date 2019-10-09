# Botões de Compartilhar

Para que o link de compartilhar apareça no formato de **popup** é preciso acrescentar a classe `share` na tag **a**

Ex.

```html
<ul class="information-center-share">
    <li><span><strong>Compartilhar</strong></span></li>
    <li>
        <a href="http://www.facebook.com/sharer.php?u={{ urlencode($article->url) }}" title="Facebook" class="share">
            <svg role="img" viewBox="0 0 9 19">
                <use xlink:href="/svg/sprite.svg#facebook"/>
            </svg>
        </a>
    </li>
    <li>
        <a href="https://twitter.com/share?url={{ urlencode($article->url) }}" title="Twitter" class="share">
            <svg role="img" viewBox="0 0 21 15.88">
                <use xlink:href="/svg/sprite.svg#twitter"/>
            </svg>
        </a>
    </li>
    <li>
        <a href="http://www.linkedin.com/shareArticle?mini=true&amp;url={{ urlencode($article->url) }}" title="Linkedin" class="share">
            <svg role="img" viewBox="0 0 18.312 16.88">
                <use xlink:href="/svg/sprite.svg#linkedin"/>
            </svg>
        </a>
    </li>
</ul>
```