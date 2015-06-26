# Django-Reversion

We use this app for versioning in the exam app. The app's [documentation](https://django-reversion.readthedocs.org/en/latest/api.html) provides a good overview of how it works.

We used the [middleware](https://django-reversion.readthedocs.org/en/latest/api.html#revisionmiddleware) method to add reversion to our project. We registered models with reversion through the [admin page](https://django-reversion.readthedocs.org/en/latest/api.html#automatic-registration-by-the-admin-interface).

    class MultipleChoiceOptionInLine(admin.TabularInline):
        model = MultipleChoiceOption
        list_display = ('text','question', 'rank', 'pk')
    
    
    class ExamAdmin(admin.ModelAdmin):
        fields = ('name','description')
    
    
    class FreeResponseQuestionAdmin(reversion.VersionAdmin):
        list_display = ('question', 'exam', 'content_type', 'content_object', 'image', 'rank', 'optional', 'pk')
    
    
    class MultipleChoiceQuestionAdmin(reversion.VersionAdmin):
        list_display = ('question','exam', 'content_type', 'content_object',  'image', 'rank', 'optional', 'pk')
        inlines = [MultipleChoiceOptionInLine]


By doing this, these registration calls are made automatically:

    reversion.register(FreeResponseQuestion)
    reversion.register(MultipleChoiceQuestion, follow=("multiplechoiceoption_set"))
    reversion.register(MultipleChoiceOption)

Now, FreeResponseQuestion, MultipleChoiceQuestion, and MultipleChoiceOption are registered. Even though MultipleChoiceOption is not explicitly registered, it is registered because it is an inline for MultipleChoiceQuestionAdmin.  In fact, if we did register MultipleChoiceOption twice as both an `admin.TabularInline` and a `reversion.VersionAdmin`, **this would cause problems** (which is how it used to be, and it caused a lot of frustration).