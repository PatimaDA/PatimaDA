class FatimaDehghan:

    def __init__(self):
        self.name = "Fatima Dehghan"
        self.location = "Victoria, BC, Canada"
        self.education = "MEng | University of Victoria"

        self.interests = [
            "Artificial Intelligence",
            "Machine Learning",
            "Deep Learning",
            "Computer Vision",
            "Data Science",
            "Medical Imaging"
        ]

        self.research = "American Sign Language Recognition"
        self.languages = ["English", "Persian", "Turkish", "Korean"]
        self.open_to_work = True

    def say_hi(self):
        print("Thanks for stopping by! Let's build something meaningful.")


fatima = FatimaDehghan()
fatima.say_hi()
