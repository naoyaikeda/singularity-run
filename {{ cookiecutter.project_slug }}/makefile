NAME = {{ cookiecutter.project_slug }}
{{ cookiecutter.project_slug }}.sif: {{ cookiecutter.project_slug }}.def
	singularity build --fakeroot $(NAME).sif $(NAME).def
clean:
	rm -f $(NAME)
shell:
	singularity shell --cleanenv $(NAME)
