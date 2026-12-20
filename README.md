# chapter05
async function get_data() {
    const btn = document.getElementById("btn-display");
    const container = document.getElementById("profiles-container") || document.getElementById("body");

    // Disable button and show loading state
    btn.disabled = true;
    btn.textContent = "Loading...";

    // Clear previous cards so clicking twice doesn't duplicate them
    const existingCards = container.querySelectorAll(".profile-card");
    existingCards.forEach(card => card.remove());

    try {
        const response = await fetch("https://jsonplaceholder.typicode.com/posts?userId=1&_limit=10");

        if (!response.ok) {
            throw new Error(`HTTP error! Status: ${response.status}`);
        }

        const data = await response.json();

        data.forEach(element => {
            const card = document.createElement("div");
            card.className = "profile-card";

            const title = document.createElement("h1");
            title.textContent = element.title;

            const bodyText = document.createElement("p");
            bodyText.textContent = element.body;

            card.appendChild(title);
            card.appendChild(bodyText);
            container.appendChild(card);
        });

        btn.textContent = "Reload documents";
    } catch (error) {
        console.error("Error while fetching data:", error);

        const errorCard = document.createElement("div");
        errorCard.className = "profile-card error-card";
        errorCard.innerHTML = `<h1>Oops!</h1><p>Failed to load documents. Please try again.</p>`;
        container.appendChild(errorCard);

        btn.textContent = "Retry";
    } finally {
        btn.disabled = false;
    }
}

document.getElementById("btn-display").addEventListener("click", get_data);
