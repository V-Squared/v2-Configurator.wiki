### Q:Why does the V²Configurator have two carts?
**A:** Our aim is to deliver fully functional configurations to the user of the configurator. There will be two scenarios: A) All parts are available in the online shop. In such case 3rd Party parts are not needed. B) Lets take our first Use Case as example. To build a working ViCase computer you need our ViCase Parts but also you need parts from third parts, such as motherboard and CPU. For the users convenience we have 2 shopping carts for the two shopping locations. As Admin you can disable the 3rd party shopping cart by simply not filling out 3rd party parts in the Json file.

### Q: Why not use MySQL instead of Json
**Short A:** Json delivers same benefits (for this project) at a much lighter footprint with increased compatibility and greatly reduced learning curve for the admin.

**Long A:** Everything would be more heavy when using MySQL. The server requirements would be higher. E.g. we no longer could host the Demo on GitHub Pages. The development process would be much more heavy. Because we can host the Demo on GitHub Pages, we have an integrated test environment with GitHub. This makes it so much easier for casual contributors! Last but not least not everybody is familiar with MySQL. Instead using Json is very simple. And thanks to the Json Form Editor the comfort of working on your data is actually the same. 

# Reference
- [V²Trello►V²Configurator►Wiki►FAQ](https://trello.com/c/Xf3KWIX0/112-v-configurator-wiki-faq)
