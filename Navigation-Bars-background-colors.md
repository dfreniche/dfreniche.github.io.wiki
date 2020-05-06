Problem: I just want to change the background color of a navigation bar. If I go to a Navigation Controller > Navigation Bar in a Storyboard and change `Bar Tint` nothing happens. That's because I've set in my `viewDidLoad`

```
navigationController?.navigationBar.prefersLargeTitles = true
```

> In iOS 13 and later, a large title navigation bar doesn’t include a background material or shadow by default. Also, a large title transitions to a standard title as people begin scrolling the content


        navigationController?.navigationBar.prefersLargeTitles = true
        
        if #available(iOS 13.0, *) {
            let navBarAppearance = UINavigationBarAppearance()
            navBarAppearance.configureWithOpaqueBackground()
            navBarAppearance.titleTextAttributes = [.foregroundColor: UIColor.white]
            navBarAppearance.largeTitleTextAttributes = [.foregroundColor: UIColor.white]
            navBarAppearance.backgroundColor = .systemBlue
            navigationController?.navigationBar.standardAppearance = navBarAppearance
            navigationController?.navigationBar.scrollEdgeAppearance = navBarAppearance
            // No need to set compactAppearance as "If not set, the standardAppearance will be used instead."
            navigationController?.navigationBar.compactAppearance = navBarAppearance

        }

---

Ref: https://stackoverflow.com/questions/56556254/in-ios13-the-status-bar-background-colour-is-different-from-the-navigation-bar-i
